# hydro-userimport-domain
导入用户时顺便指定加入的域及角色，实现大批量导入新用户

# userimport-domain

A Hydro OJ addon that extends user import with domain enrollment and role assignment.

## Features

- Keeps the built-in `/manage/userimport` account-only import form
- Adds a second import form on `/manage/userimport` for domain enrollment and role assignment
- Supports an extended format with **domain** and **role** columns
- Domain can be specified by **internal ID** (e.g. `system`) or **display name** (e.g. `c++`)
- Role is validated against the domain's actual role list before import
- Preview mode shows exactly what will be imported before committing
- Uses one combined `/manage/userimport` page with two textareas and two button groups

## URL

```
/manage/userimport-domain
```

The route is kept as an AJAX endpoint for the second form on `/manage/userimport`.

## Input Format

Comma or tab separated, one user per line:

| Columns | Format                                                 |
| ------- | ------------------------------------------------------ |
| 3       | `email, username, password`                            |
| 4       | `email, username, password, domain`                    |
| 5       | `email, username, password, domain, role`              |
| 6       | `email, username, password, displayName, domain, role` |

- **domain**: domain `_id` (e.g. `system`) or display name (e.g. `c++`) — both work
- **role**: any role defined in that domain (e.g. `stu`, `default`); defaults to `default` if omitted
- **displayName**: optional display name shown in the domain (6-column format only)

## Examples

```
# Create user only (no domain)
foo@example.com,user1,password1

# Create and enroll in domain with default role
foo@example.com,user1,password1,system

# Create and enroll with specific role (most common)
foo@example.com,user1,password1,system,stu
foo@example.com,user1,password1,c++,stu

# Create with display name and enroll
foo@example.com,user1,password1,Alice,system,stu
```

## Usage

1. Go to `/manage/userimport`
2. Paste account-only rows into the first textarea, or domain/role rows into the second textarea
3. Click **Preview** to validate — check the output for any errors
4. If preview looks correct, click **Import**

## File Structure

```
user-import-with-domain/
  index.ts                        ← main plugin file
  package.json
  templates/
    manage_user_import.html       ← built-in import page plus domain/role form
    userimport_domain.html        ← page template
```

## index.ts (working version on server)

The key implementation details:

- Validators (`isEmail`, `isUname`, `isPassword`) are defined inline as regex functions — they are NOT exported from the `hydrooj` package
- Models are accessed via `global.Hydro.model.user` and `global.Hydro.model.domain` inside handler methods — NOT imported at module level
- `db.collection('domain')` is called at module level (safe, db is connected by load time)
- Domain resolution tries `DomainModel.get(input)` first (matches `_id`), then falls back to `collDomain.findOne({ name: input })` (matches display name)
- Route is registered as `/manage/userimport-domain` for AJAX POST from the combined page
- `templates/manage_user_import.html` overrides the built-in import template to show both import forms

## Installation

```bash
hydrooj addon add /path/to/user-import-with-domain
pm2 restart hydrooj
```

## Troubleshooting

| Error                                                        | Cause                                                        | Fix                                                          |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `Cannot read properties of undefined (reading 'validator')`  | Used `global.Hydro.lib.validator` — undefined in this version | Use inline regex validators                                  |
| `(0, import_hydrooj.isEmail) is not a function`              | `isEmail` not exported from `hydrooj` package                | Use inline regex validators                                  |
| `Cannot read properties of undefined (reading 'getByEmail')` | Imported `user as UserModel` from `hydrooj` — undefined      | Use `global.Hydro.model.user` inside handler                 |
| `Addon load fail`                                            | Wrong entry filename (`handler.ts` instead of `index.ts`)    | Cordis-based Hydro loads from `index.ts`                     |
| Plugin loads but `apply` never called                        | Top-level `db.collection()` crash at require-time            | Move db calls inside `apply()` or handler methods            |

## License

This project is licensed under the AGPL-3.0-or-later license, in accordance with the Hydro OJ framework.

### Additional Terms (per Hydro AGPL-3.0-or-later)

Based on AGPL3 Section 7, when using this software, you must comply with the following additional terms:

1. Do not remove the copyright notice and attribution of this project. (__AGPL3 7(b)__)
2. When redistributing modified versions of this software, indicate the modifications in a recognizable way in the software name or version number. (__AGPL3 7(c)__)
3. Unless permitted, do not use the author's name for promotional purposes. (__AGPL3 7(d)__)

That is: When deploying Hydro, keep the "Powered by Hydro" text at the bottom, with "Hydro" linking to `hydro.js.org/this repository/fork`. If you modify/extend the source code, you must also open-source it under AGPL-3.0-or-later, and indicate in the footer as "Powered by Hydro, Modified by xxx".

For commercial closed-source usage, please contact the Hydro team to purchase alternative licensing.

## 批量修改密码

在 `/manage/userimport` 页面的“批量修改密码”区域选择修改方式：

- **选择用户，统一设置密码**：使用与原生小组管理相同的用户搜索多选器，搜索用户名或 UID，支持输入用空格分隔的多个用户名，按回车精确匹配并批量选中；自动去重并提示未找到的用户名。选中多名用户后输入统一的新密码。
- **文本输入，逐人指定密码**：保留每行 `username, password` 的格式，支持 Tab 分隔、空行和 `#` 注释。

两种模式均支持预览和执行，要求系统编辑权限，密码至少 5 个字符。预览不会修改密码；执行会逐个处理，显示结果，并沿用原有的令牌清理逻辑。

选择用户模式也支持搜索、多选当前域的小组。执行时按小组的最新成员合并手动选择的用户，并按 UID 去重；预览列出实际受影响的用户，小组不存在时整批停止且不修改密码。
