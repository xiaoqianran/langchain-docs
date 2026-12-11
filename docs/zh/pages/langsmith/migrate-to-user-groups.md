<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Migrate from group naming conventions to user groups | https://docs.langchain.com/langsmith/migrate-to-user-groups -->

# 从组命名约定迁移到用户组

将工作区访问权从 SCIM 或 SSO 组移至将遵循命名约定的组同步到从身份提供商同步的用户组。

本指南将工作区访问权限移至从 IdP 同步的 [user groups](/langsmith/user-groups#sync-user-group-members-from-your-identity-provider)。它适用于[group naming convention](/langsmith/user-management#group-naming-convention)之后的[SCIM](/langsmith/user-management#set-up-scim-for-your-organization)和[SSO Groups Sync](/langsmith/user-management#sso-groups-sync-alternative)组。

迁移后，您的 IdP 组可以具有任何名称。

> [!注意]
>
> **用户组不设置[organization roles](/langsmith/rbac#organization-roles)。**保留仅设置组织角色的组，例如`LS:Organization Admins`。

## 迁移如何进行

1. **脚本为每个旧组创建一个用户组。** 用户组持有 [workspace role](/langsmith/rbac#workspace-roles) 并按名称指向 IdP 组。
2. **IdP 在下一个[sync](/langsmith/user-groups#sync-behavior) 填充用户组。** 在切换之前，每个成员持有该角色两次。他们的访问权限不会改变。
3. **您重命名 IdP 组。** 命名约定停止应用，用户组保留访问权限。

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

## 脚本如何命名用户组该脚本为每个旧组创建一个用户组，并使用旧组的名称和工作区角色。具有相同成员的旧组将成为一个用户组。它的名称是它授予的`workspace:role`对，例如`Prod:Editor Staging:Admin`。该报告在 `idp_groups_to_create` 下列出了这些名称，您可以在 IdP 中创建它们。通过 `--one-per-group` 跳过合并。

该脚本通过两种方式查找旧组名称：

* **SCIM**：LangSmith 存储每个成员的 IdP 组名称，脚本使用它们。
* **SSO 组同步**：LangSmith 不存储组声明，因此脚本使用组织的 [separator](/langsmith/user-management#configure-custom-separator) 将每个名称重建为 `LS:<organization role>:<workspace>:<workspace role>`。如果您的组名称不以 `LS` 和分隔符开头，请将其开头的文本传递给 `--prefix`，例如 `--prefix "Groups-"`。

## 先决条件

* 为您的组织启用的用户组。在自托管上，这需要 LangSmith 0.18 或更高版本。参见[Enable user groups](/langsmith/user-groups#enable-user-groups-for-self-hosted-deployments)。
* [API key](/langsmith/create-account-api-key) 对应 [Organization Admin](/langsmith/rbac#organization-admin)
* 您的组织 ID，来自 **设置** > **组织**
* Python 3 和 [jq](https://jqlang.org/download/)。这些脚本不使用额外的 Python 包。

将 [Scripts](#scripts) 中的两个脚本保存为 `migrate_to_user_groups.py` 和 `verify_access.py`。然后设置：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
export LANGSMITH_ENDPOINT="https://api.smith.langchain.com"  # or your self-hosted or regional URL
export LANGSMITH_API_KEY="<api-key>"
export LANGSMITH_ORGANIZATION_ID="<organization-id>"
```**组织角色**：工作区组（例如 `LS:Organization User:Prod:Editor`）还设置成员的组织角色。要在切换后保留该角色，请在切换前为这些成员提供一个仅限组织角色的组，例如 `LS:Organization User`。

> [选项卡] SCIM
>
> 如果没有仅限组织角色的组，SCIM 在切换后将成员设置为 [Organization User](/langsmith/rbac#organization-user)。步骤 2 中的`plan.json` 列出了`org_roles_without_own_group` 下受影响的角色。

> [选项卡] SSO 组同步
>
> 如果没有仅限组织角色的组，SSO 组同步会在切换后将成员设置为 [Organization Viewer](/langsmith/rbac#organization-viewer)。

## 迁移

**1.快照当前访问**

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
python3 verify_access.py > access-before.json
```

快照记录每个成员的工作区角色，包括来自用户组的角色。

**2.预览迁移**

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
python3 migrate_to_user_groups.py > plan.json
```

该脚本接受两个选项：

* `--one-per-group`：跳过[merging](#how-the-script-names-user-groups)。
* `--prefix`：[SSO group names](#how-the-script-names-user-groups) 开头的文本。默认为`LS`和分隔符，例如`LS:`。

在 SSO 组同步下，将 `plan.json` 中的名称与您的 IdP 组名称进行比较。

**3.运行迁移**

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
python3 migrate_to_user_groups.py --plan plan.json --execute > migration-report.json
```

该脚本在 `plan.json` 中创建用户组。要更改其中一个，请先编辑其 `name`、`idp_group_name` 或 `grants`。

**4.确认没有任何改变**

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
python3 verify_access.py --before access-before.json
```寻找`access unchanged`。否则，输出将列出其访问权限与快照不同的每个成员。该脚本不添加任何成员。这里的差异来自其他方面，例如运行期间的同步或手动更改。在继续之前先进行调查。

**5.等待同步**

创建 `migration-report.json` 中`idp_groups_to_create` 下列出的每个 IdP 组，并显示成员。对于`--one-per-group`，该列表是空的。

> [选项卡] SCIM
>
> SCIM 在 IdP 的下一次推送、预定或更改时填充每个用户组。

> [选项卡] SSO 组同步
>
> SSO 组同步会在每个成员下次登录时填充每个用户组。

在继续之前，请在LangSmith中确认每个用户组都列出了其成员。

**6。切换组**

为每个 IdP 组选择任意新名称，例如 `prod-editors`。作为飞行员，您可以一次切换每个组，也可以先切换一组。

首先，将用户组指向他们的新名称。列出需要新名称的用户组：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
jq -r '.user_groups[] | select(.merged_from == []) | .name' migration-report.json
```

对于每一个，打开组织 **设置** > **用户组** 下的用户组，并将 **IdP 组** 设置为新名称。

然后更新您的 IdP。切换在下次同步时生效。> [选项卡] SCIM
>
> 1. 对于上面列表中的每个用户组，创建一个具有新名称和相同成员的 IdP 组。删除旧组。
>
> 2. 从您的 IdP 中删除以下组：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>    jq -r '.user_groups[].merged_from[]' migration-report.json
>    ```
>
> 3. 触发来自 IdP 的推送，或等待其下一次推送。

> [选项卡] SSO 组同步
>
> 1. 对于上面列表中的每个用户组，将 IdP 组重命名为新名称。
>
> 2. 从您的 IdP 中删除以下组：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>    jq -r '.user_groups[].merged_from[]' migration-report.json
>    ```
>
> 3. 让每个成员登录。

**7.验证**

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
python3 verify_access.py --before access-before.json
```

寻找`access unchanged`。否则，输出将列出其访问权限与快照不同的每个成员。缺少工作区角色意味着用户组与重命名的 IdP 组不匹配。修复用户组的 **IdP 组** 名称，等待同步，然后再次运行检查。

要立即恢复访问，请恢复旧的 IdP 组。下一次同步将恢复命名约定授予的角色。

> [选项卡] SCIM
>
> 使用旧名称和相同成员创建 IdP 组。

> [选项卡] SSO 组同步
>
> 将 IdP 组重命名回其旧名称。

还要确认用户可以执行哪些操作，请让试点用户登录并在迁移的工作区中执行操作。例如，编辑器创建一个跟踪项目。

## 需要了解的行为### 计划和报告文件

`plan.json` 列出了要创建的每个用户组、其工作区角色以及`members_from_idp_group` 下的 IdP 组中预期的成员。在 SSO 组同步下，该列表来自当前角色，而不是来自 IdP。 `affected_members` 列出每个人的相同数据。

### 重播

重新运行会跳过名称存在的任何用户组。即使先前的运行在添加工作区角色或 IdP 链接之前停止，它也会跳过它。要完成中断的运行，请删除LangSmith中不完整的用户组并重新运行。每次运行的报告都会列出它创建的内容。

### 已同步成员

不要手动将成员添加到同步的用户组。下一次同步会将其成员重置为 IdP 组。

## 脚本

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

## 另请参阅

* [User Groups](/langsmith/user-groups)
* [Group naming convention](/langsmith/user-management#group-naming-convention)
* [SSO Groups Sync](/langsmith/user-management#sso-groups-sync-alternative)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/migrate-to-user-groups.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。