<!-- langchain-docs: Migrate from group naming conventions to user groups | https://docs.langchain.com/langsmith/migrate-to-user-groups -->

# Migrate from group naming conventions to user groups

Move workspace access from SCIM or SSO Groups Sync groups that follow the naming convention to user groups synced from your identity provider.

This guide moves workspace access to [user groups](/langsmith/user-groups#sync-user-group-members-from-your-identity-provider) synced from your IdP. It applies to [SCIM](/langsmith/user-management#set-up-scim-for-your-organization) and [SSO Groups Sync](/langsmith/user-management#sso-groups-sync-alternative) groups that follow the [group naming convention](/langsmith/user-management#group-naming-convention).

After the migration, your IdP groups can have any name.

> [!NOTE]
>
> **User groups do not set [organization roles](/langsmith/rbac#organization-roles).** Keep groups that only set an organization role, such as `LS:Organization Admins`.

## How the migration works

1. **The script creates a user group for each legacy group.** The user group holds the [workspace role](/langsmith/rbac#workspace-roles) and points at the IdP group by name.
2. **The IdP fills the user group at the next [sync](/langsmith/user-groups#sync-behavior).** Until cutover, each member holds the role twice. Their access does not change.
3. **You rename the IdP group.** The naming convention stops applying, and the user group keeps the access.

```mermaid theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
flowchart TB
  subgraph p1["Before"]
    direction LR
    a1["IdP group<br/>LS:Organization User<br/>:Prod:Editor"] -- "Editor via SCIM or SSO" --> m1["Member"]
  end
  subgraph p2["After the script runs"]
    direction LR
    a2["IdP group<br/>LS:Organization User<br/>:Prod:Editor"] -- "Editor via SCIM or SSO" --> m2["Member"]
    u2["User group<br/>LS:Organization User<br/>:Prod:Editor"] -. "no members yet" .-> m2
  end
  subgraph p3["After a sync"]
    direction LR
    a3["IdP group<br/>LS:Organization User<br/>:Prod:Editor"] -- "Editor via SCIM or SSO" --> m3["Member"]
    a3 -- "name matches" --> u3["User group"] -- "Editor via user group" --> m3
  end
  subgraph p4["After you rename the IdP group"]
    direction LR
    a4["IdP group<br/>prod-editors"] -- "name matches" --> u4["User group"] -- "Editor via user group" --> m4["Member"]
  end
  p1 -- "run migrate_to_user_groups.py" --> p2 -- "wait for a sync" --> p3 -- "rename in the IdP" --> p4
```

## How the script names user groups

The script makes one user group per legacy group, with the legacy group's name and workspace role. Legacy groups with the same members become one user group instead. Its name is the `workspace:role` pairs it grants, for example `Prod:Editor Staging:Admin`. The report lists these names under `idp_groups_to_create`, and you create them in your IdP. Pass `--one-per-group` to skip merging.

The script finds the legacy group names in two ways:

* **SCIM**: LangSmith stores each member's IdP group names, and the script uses them.
* **SSO Groups Sync**: LangSmith does not store the groups claim, so the script rebuilds each name as `LS:<organization role>:<workspace>:<workspace role>` with the organization's [separator](/langsmith/user-management#configure-custom-separator). If your group names do not start with `LS` and the separator, pass the text they start with to `--prefix`, for example `--prefix "Groups-"`.

## Prerequisites

* User groups enabled for your organization. On self-hosted, this requires LangSmith 0.18 or later. See [Enable user groups](/langsmith/user-groups#enable-user-groups-for-self-hosted-deployments).
* An [API key](/langsmith/create-account-api-key) for an [Organization Admin](/langsmith/rbac#organization-admin)
* Your organization ID from **Settings** > **Organization**
* Python 3 and [jq](https://jqlang.org/download/). The scripts use no additional Python packages.

Save the two scripts from [Scripts](#scripts) as `migrate_to_user_groups.py` and `verify_access.py`. Then set:

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
export LANGSMITH_ENDPOINT="https://api.smith.langchain.com"  # or your self-hosted or regional URL
export LANGSMITH_API_KEY="<api-key>"
export LANGSMITH_ORGANIZATION_ID="<organization-id>"
```

**Organization roles**: A workspace group such as `LS:Organization User:Prod:Editor` also sets the member's organization role. To keep that role after cutover, give those members an organization-role-only group such as `LS:Organization User` before cutover.

> [tab] SCIM
>
> Without an organization-role-only group, SCIM sets the member to [Organization User](/langsmith/rbac#organization-user) after cutover. `plan.json` from step 2 lists affected roles under `org_roles_without_own_group`.

> [tab] SSO Groups Sync
>
> Without an organization-role-only group, SSO Groups Sync sets the member to [Organization Viewer](/langsmith/rbac#organization-viewer) after cutover.

## Migrate

**1. Snapshot current access**

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
python3 verify_access.py > access-before.json
```

The snapshot records each member's workspace roles, including roles from user groups.

**2. Preview the migration**

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
python3 migrate_to_user_groups.py > plan.json
```

The script accepts two options:

* `--one-per-group`: skip [merging](#how-the-script-names-user-groups).
* `--prefix`: the text your [SSO group names](#how-the-script-names-user-groups) start with. The default is `LS` and the separator, such as `LS:`.

Under SSO Groups Sync, compare the names in `plan.json` to your IdP group names.

**3. Run the migration**

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
python3 migrate_to_user_groups.py --plan plan.json --execute > migration-report.json
```

The script creates the user groups in `plan.json`. To change one, edit its `name`, `idp_group_name`, or `grants` first.

**4. Confirm nothing changed**

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
python3 verify_access.py --before access-before.json
```

Look for `access unchanged`. Otherwise the output lists each member whose access differs from the snapshot. The script adds no members. A difference here comes from something else, such as a sync or a manual change during the run. Investigate before you continue.

**5. Wait for a sync**

Create each IdP group listed under `idp_groups_to_create` in `migration-report.json`, with the members shown. With `--one-per-group` that list is empty.

> [tab] SCIM
>
> SCIM fills each user group on the IdP's next push, scheduled or on change.

> [tab] SSO Groups Sync
>
> SSO Groups Sync fills each user group at each member's next login.

Confirm in LangSmith that each user group lists its members before you continue.

**6. Cut over the groups**

Choose any new name for each IdP group, for example `prod-editors`. You can cut over every group at once or one group first as a pilot.

First, point the user groups at their new names. List the user groups that need a new name:

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
jq -r '.user_groups[] | select(.merged_from == []) | .name' migration-report.json
```

For each one, open the user group under Organization **Settings** > **User Groups** and set **IdP group** to the new name.

Then update your IdP. The cutover takes effect at the next sync.

> [tab] SCIM
>
> 1. For each user group in the list above, create an IdP group with the new name and the same members. Delete the old group.
>
> 2. Remove the following groups from your IdP:
>
>    ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>    jq -r '.user_groups[].merged_from[]' migration-report.json
>    ```
>
> 3. Trigger a push from your IdP, or wait for its next push.

> [tab] SSO Groups Sync
>
> 1. For each user group in the list above, rename the IdP group to the new name.
>
> 2. Remove the following groups from your IdP:
>
>    ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>    jq -r '.user_groups[].merged_from[]' migration-report.json
>    ```
>
> 3. Have each member log in.

**7. Verify**

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
python3 verify_access.py --before access-before.json
```

Look for `access unchanged`. Otherwise the output lists each member whose access differs from the snapshot. A missing workspace role means the user group did not match the renamed IdP group. Fix the user group's **IdP group** name, wait for a sync, and run the check again.

To restore access at once, bring back the old IdP group. The next sync restores the role that the naming convention grants.

> [tab] SCIM
>
> Create an IdP group with the old name and the same members.

> [tab] SSO Groups Sync
>
> Rename the IdP group back to its old name.

To also confirm what a user can do, have a pilot user sign in and act in a migrated workspace. For example, an Editor creates a tracing project.

## Behavior to know

### Plan and report files

`plan.json` lists each user group to create, its workspace roles, and the members expected from its IdP group under `members_from_idp_group`. Under SSO Groups Sync that list comes from current roles, not from the IdP. `affected_members` lists the same data per person.

### Reruns

A rerun skips any user group whose name exists. It skips it even when an earlier run stopped before adding the workspace role or IdP link. To finish an interrupted run, delete the incomplete user group in LangSmith and rerun. Each run's report lists what it created.

### Synced members

Do not add members by hand to a synced user group. The next sync resets its members to the IdP group.

## Scripts

### migrate_to_user_groups.py

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
#!/usr/bin/env python3
"""Create one IdP-synced user group per legacy workspace-role group.

SCIM: group names come from each member's stored SCIM groups.
SSO Groups Sync: names are rebuilt from each member's current workspace roles.
Org-role-only groups are not part of the migration. No members are added;
the next SCIM change or SSO login fills each user group.

Legacy groups whose members are identical become one user group that holds
all of their workspace roles. Its name and IdP group name are the
workspace:role pairs sorted and joined by spaces, cut to 255 characters;
create that IdP group with the listed members before it can sync. With
--one-per-group, every legacy group becomes its own user group instead.

Without --execute the script only reports. To change the first cut, edit that
report and pass it back with --plan:
the user groups in that file are created as written.
"""

import argparse
import json
import os
import sys
from urllib.error import HTTPError, URLError
from urllib.parse import urlencode
from urllib.request import Request, urlopen

PAGE_SIZE = 500
TIMEOUT = 30
BASE_URL = os.environ["LANGSMITH_ENDPOINT"].rstrip("/")
HEADERS = {
    "X-API-Key": os.environ["LANGSMITH_API_KEY"],
    "X-Organization-Id": os.environ["LANGSMITH_ORGANIZATION_ID"],
    "Content-Type": "application/json",
}
USER_GROUPS = "/api/v1/platform/orgs/current/user-groups"
MAX_NAME_LENGTH = 255
BUILTIN_ORG_ROLES = {
    "organizationadmin",
    "organizationoperator",
    "organizationuser",
    "organizationviewer",
    "organizationrestricted",
}


def request(method, path, body=None, query=None):
    url = BASE_URL + path + ("?" + urlencode(query) if query else "")
    data = json.dumps(body).encode() if body is not None else None
    with urlopen(
        Request(url, data=data, headers=HEADERS, method=method), timeout=TIMEOUT
    ) as response:
        raw = response.read()
        return (json.loads(raw) if raw else None), response.headers


def get_members():
    members, offset = [], 0
    while True:
        page, headers = request(
            "GET",
            "/api/v1/platform/orgs/current/members",
            query={"active_is": "true", "limit": PAGE_SIZE, "offset": offset},
        )
        if headers.get("X-Members-List-All-Workspaces") != "true":
            raise RuntimeError(
                "Partial member list. Use an API key with organization:members:manage."
            )
        members.extend(page)
        if len(page) < PAGE_SIZE:
            return members
        offset += len(page)


def list_all(path):
    """Follow next_cursor until the user-group endpoint has no more pages."""
    results, cursor = [], None
    while True:
        query = {"page_size": 100}
        if cursor:
            query["cursor"] = cursor
        page, _ = request("GET", path, query=query)
        results.extend(page["items"])
        cursor = page.get("next_cursor")
        if not cursor:
            return results


def normalize(name):
    return "".join(name.lower().split())


def parse_scim_name(name, sep, org_roles, workspaces, ws_roles):
    """Return (workspace_id, role_id) for a workspace-bearing group name, else None."""
    parts = name.split(sep)
    for k in range(1, len(parts) - 1):
        head = normalize(sep.join(parts[:k]))
        if not any(head.endswith(role) for role in org_roles):
            continue
        workspace = sep.join(parts[k:-1])
        role = normalize(parts[-1])
        if workspace in workspaces and role in ws_roles:
            return workspaces[workspace], ws_roles[role]
    return None


def org_roles_without_own_group(members, sep, org_roles):
    """SCIM only: org roles that workspace groups grant but no org-only group does."""
    names = {g["name"] for m in members for g in m.get("scim_groups") or []}
    granted, covered = set(), set()
    for name in names:
        parts = name.split(sep)
        for k in range(1, len(parts) + 1):
            head = normalize(sep.join(parts[:k]))
            role = next((r for r in org_roles if head.endswith(r)), None)
            if role:
                (covered if k == len(parts) else granted).add(role)
                break
    return sorted(org_roles[r] for r in granted - covered)


def legacy_groups(mode, prefix, sep, members, org_roles, workspaces, ws_roles):
    """Return {legacy name: (workspace_id, role_id, member emails)} and skipped names."""
    groups, skipped = {}, []
    if mode == "scim":
        names = sorted({g["name"] for m in members for g in m.get("scim_groups") or []})
        for name in names:
            target = parse_scim_name(name, sep, org_roles, workspaces, ws_roles)
            if target:
                emails = sorted(
                    m["email"]
                    for m in members
                    if name in {g["name"] for g in m.get("scim_groups") or []}
                )
                groups[name] = (*target, emails)
            elif len(name.split(sep)) > 2:
                skipped.append(name)
    else:
        for m in members:
            org_role = normalize(m["role_name"])
            if org_role in ("organizationadmin", "organizationadmins"):
                continue
            head = (
                prefix
                if prefix is not None and org_role in BUILTIN_ORG_ROLES
                else "LS" + sep
            )
            for w in m.get("workspace_memberships", []):
                name = head + sep.join(
                    [m["role_name"], w["workspace_name"], w["role_name"]]
                )
                entry = groups.setdefault(name, (w["workspace_id"], w["role_id"], []))
                entry[2].append(m["email"])
        for entry in groups.values():
            entry[2].sort()
    return groups, skipped


def plan_user_groups(groups, consolidate, sep, workspace_names, role_names):
    """Turn legacy groups into the user groups to create, merging identical member sets."""
    clusters = {}
    for name, (workspace_id, role_id, emails) in sorted(groups.items()):
        key = tuple(emails) if consolidate else name
        clusters.setdefault(key, []).append((name, workspace_id, role_id, emails))

    planned = []
    for cluster in clusters.values():
        merged = len(cluster) > 1
        grants = sorted(
            (workspace_names[w], role_names[r], w, r) for _, w, r, _ in cluster
        )
        name = (
            " ".join(f"{w}{sep}{r}" for w, r, _, _ in grants)[:MAX_NAME_LENGTH]
            if merged
            else cluster[0][0]
        )
        planned.append(
            {
                "name": name,
                "idp_group_name": name,
                "grants": [
                    {"workspace": w, "role": r, "workspace_id": wid, "role_id": rid}
                    for w, r, wid, rid in grants
                ],
                "members_from_idp_group": cluster[0][3],
                "merged_from": [legacy for legacy, _, _, _ in cluster]
                if merged
                else [],
                "idp_group_to_create": merged,
            }
        )
    return sorted(planned, key=lambda g: g["name"])


def generate_report(planned, existing, args, mode, sep, skipped, members, org_roles):
    """Mark each planned user group's status and derive the per-member and IdP views."""
    report = {
        "mode": mode,
        "separator": sep,
        "consolidate": not args.one_per_group,
        "plan": args.plan,
        "dry_run": not args.execute,
        "user_groups": planned,
        "idp_groups_to_create": [],
        "skipped": skipped,
        "org_roles_without_own_group": org_roles_without_own_group(
            members, sep, org_roles
        )
        if mode == "scim"
        else [],
        "affected_members": {},
    }
    for entry in planned:
        if entry["name"] in existing:
            entry["status"] = "exists"
        else:
            entry["status"] = "created" if args.execute else "planned"
        if entry["idp_group_to_create"]:
            report["idp_groups_to_create"].append(
                {
                    "name": entry["idp_group_name"],
                    "members": entry["members_from_idp_group"],
                }
            )
        for email in entry["members_from_idp_group"]:
            report["affected_members"].setdefault(email, []).append(
                {
                    "user_group": entry["name"],
                    "grants": [
                        g["workspace"] + " / " + g["role"] for g in entry["grants"]
                    ],
                }
            )
    return report


def create_user_group(entry):
    """Create the user group, add its workspace roles, link its IdP group, and return its id."""
    group, _ = request(
        "POST",
        USER_GROUPS,
        {
            "name": entry["name"],
            "description": "Migrated from IdP group "
            + ", ".join(entry["merged_from"] or [entry["name"]]),
        },
    )
    for g in entry["grants"]:
        request(
            "POST",
            f"{USER_GROUPS}/{group['id']}/workspaces",
            {"workspace_id": g["workspace_id"], "role_id": g["role_id"]},
        )
    request(
        "PATCH",
        f"{USER_GROUPS}/{group['id']}",
        {"idp_group_name": entry["idp_group_name"], "idp_sync_enabled": True},
    )
    return group["id"]


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--mode", choices=["scim", "sso", "auto"], default="auto")
    parser.add_argument(
        "--prefix",
        help="text before the organization role in your SSO group names, including its delimiter; default LS plus the separator",
    )
    parser.add_argument(
        "--one-per-group",
        action="store_true",
        help="create one user group per legacy group instead of merging identical member lists",
    )
    parser.add_argument(
        "--execute",
        action="store_true",
        help="make changes; without it the script only reports what it would do",
    )
    parser.add_argument(
        "--plan",
        help="report from an earlier dry run; its user groups are created as written",
    )
    args = parser.parse_args()
    info, _ = request("GET", "/api/v1/orgs/current/info")
    sep = info.get("scim_group_name_separator") or ":"
    roles, _ = request("GET", "/api/v1/orgs/current/roles")
    org_roles = {
        normalize(r["display_name"]): r["display_name"]
        for r in roles
        if r["access_scope"] == "organization"
    }
    ws_roles = {
        normalize(r["display_name"]): r["id"]
        for r in roles
        if r["access_scope"] == "workspace"
    }
    role_names = {
        r["id"]: r["display_name"] for r in roles if r["access_scope"] == "workspace"
    }
    tenants, _ = request("GET", "/api/v1/workspaces")
    workspaces = {t["display_name"]: t["id"] for t in tenants}
    workspace_names = {v: k for k, v in workspaces.items()}
    members = get_members()

    mode = args.mode
    if mode == "auto":
        mode = "scim" if any(m.get("scim_groups") for m in members) else "sso"
    groups, skipped = legacy_groups(
        mode, args.prefix, sep, members, org_roles, workspaces, ws_roles
    )
    planned = plan_user_groups(
        groups, not args.one_per_group, sep, workspace_names, role_names
    )
    if args.plan:
        with open(args.plan) as f:
            planned = json.load(f)["user_groups"]
        for entry in planned:
            entry.pop("status", None)
            entry.pop("user_group_id", None)

    existing = {g["name"] for g in list_all(USER_GROUPS)}
    report = generate_report(
        planned, existing, args, mode, sep, skipped, members, org_roles
    )

    for entry in report["user_groups"]:
        summary = ", ".join(g["workspace"] + " / " + g["role"] for g in entry["grants"])
        count = len(entry["members_from_idp_group"])
        verb = "creating" if entry["status"] == "created" else entry["status"] + ":"
        print(f"{verb} {entry['name']} -> {summary} ({count} members)", file=sys.stderr)
        if entry["status"] == "created":
            entry["user_group_id"] = create_user_group(entry)

    json.dump(report, sys.stdout, indent=2)
    print()


if __name__ == "__main__":
    try:
        main()
    except (HTTPError, URLError, ValueError, RuntimeError, KeyError) as error:
        detail = (
            error.read().decode(errors="replace")[:500]
            if isinstance(error, HTTPError)
            else ""
        )
        print(f"Error: {error} {detail}", file=sys.stderr)
        sys.exit(1)
```

### verify_access.py

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
#!/usr/bin/env python3
import argparse
import json
import os
import sys
from urllib.error import HTTPError, URLError
from urllib.parse import urlencode
from urllib.request import Request, urlopen

PAGE_SIZE = 500
TIMEOUT = 30
MEMBER_ONLY_ROLE = "Workspace Member Only"
BASE_URL = os.environ["LANGSMITH_ENDPOINT"].rstrip("/")
HEADERS = {
    "X-API-Key": os.environ["LANGSMITH_API_KEY"],
    "X-Organization-Id": os.environ["LANGSMITH_ORGANIZATION_ID"],
}
USER_GROUPS = "/api/v1/platform/orgs/current/user-groups"


def get(path, query=None):
    url = BASE_URL + path + ("?" + urlencode(query) if query else "")
    with urlopen(Request(url, headers=HEADERS), timeout=TIMEOUT) as response:
        return json.load(response), response.headers


def list_all(path):
    """Follow next_cursor until the user-group endpoint has no more pages."""
    results, cursor = [], None
    while True:
        query = {"page_size": 100}
        if cursor:
            query["cursor"] = cursor
        page, _ = get(path, query)
        results.extend(page["items"])
        cursor = page.get("next_cursor")
        if not cursor:
            return results


def get_members():
    members, offset = [], 0
    while True:
        page, headers = get(
            "/api/v1/platform/orgs/current/members",
            {"active_is": "true", "limit": PAGE_SIZE, "offset": offset},
        )
        if headers.get("X-Members-List-All-Workspaces") != "true":
            raise RuntimeError(
                "Partial member list. Use an API key with organization:members:manage."
            )
        members.extend(page)
        if len(page) < PAGE_SIZE:
            return members
        offset += len(page)


def snapshot():
    members = get_members()
    roles = {r["id"]: r["display_name"] for r in get("/api/v1/orgs/current/roles")[0]}
    workspaces = {t["id"]: t["display_name"] for t in get("/api/v1/workspaces")[0]}
    group_roles = {}
    for group in list_all(USER_GROUPS):
        grants = [
            (workspaces[g["workspace_id"]], roles[g["role_id"]])
            for g in list_all(f"{USER_GROUPS}/{group['id']}/workspaces")
        ]
        for member in list_all(f"{USER_GROUPS}/{group['id']}/members"):
            for workspace, role in grants:
                group_roles.setdefault(member["identity_id"], {}).setdefault(
                    workspace, set()
                ).add(role)

    access = {}
    for m in members:
        per_workspace = {}
        for w in m["workspace_memberships"]:
            own = set() if w["role_name"] == MEMBER_ONLY_ROLE else {w["role_name"]}
            per_workspace[w["workspace_name"]] = own
        for workspace, group_set in group_roles.get(m["id"], {}).items():
            per_workspace.setdefault(workspace, set()).update(group_set)
        access[m["email"]] = {
            "org_role": m["role_name"],
            "workspaces": {w: sorted(r) for w, r in sorted(per_workspace.items())},
        }
    return access


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument(
        "--before",
        help="snapshot JSON written by an earlier run; prints a diff and exits 1 on change",
    )
    args = parser.parse_args()

    now = snapshot()
    json.dump(now, sys.stdout, indent=2)
    print()
    if not args.before:
        return
    before = json.load(open(args.before))
    changed = False
    for email in sorted(set(before) | set(now)):
        if before.get(email) != now.get(email):
            changed = True
            print(
                f"CHANGED {email}: {before.get(email)} -> {now.get(email)}",
                file=sys.stderr,
            )
    print("access unchanged" if not changed else "access changed", file=sys.stderr)
    sys.exit(1 if changed else 0)


if __name__ == "__main__":
    try:
        main()
    except (HTTPError, URLError, ValueError, RuntimeError, KeyError) as error:
        print(f"Error: {error}", file=sys.stderr)
        sys.exit(1)
```

## See also

* [User Groups](/langsmith/user-groups)
* [Group naming convention](/langsmith/user-management#group-naming-convention)
* [SSO Groups Sync](/langsmith/user-management#sso-groups-sync-alternative)

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/migrate-to-user-groups.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).