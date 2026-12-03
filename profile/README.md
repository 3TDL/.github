# 3TDL

**企业智能组织**  
工作能力与组织运营一体落地

3TDL（Transform · Together · Trust）面向组织，建设可进入真实业务闭环的企业智能组织。

**LATTICE（晶格）**是智能组织的智能工作平台，连接企业系统、数据、知识与业务能力。**FORGE（智铸）**是智能组织的运营管理平台，构建和运营数字岗位、数字员工与数字团队。两者构成企业智能组织。统一桌面客户端「3TDL」一次登录即可进入两个产品。需要时，可由 FDE 前沿部署工程驻场装进真实业务，数据可留在您的环境。

本组织发布产品介绍与文档门面，以及官方桌面客户端安装包，**不包含**产品商业源码，也不提供源码安装或自助部署包。这不是开源项目。

## 两个产品，一条边界

| 产品 | 定位 | 公开仓库 |
| :--- | :--- | :--- |
| **LATTICE（晶格）** | 智能组织的智能工作平台：连接企业系统、数据、知识与业务能力 | [`lattice`](https://github.com/3TDL/lattice) |
| **FORGE（智铸）** | 智能组织的运营管理平台：构建和运营数字岗位、数字员工与数字团队 | [`forge`](https://github.com/3TDL/forge) |
| **桌面客户端「3TDL」** | 一次登录，进入晶格与智铸 | [`desktop`](https://github.com/3TDL/desktop) |

**FORGE 管组织，LATTICE 管工作能力。** 组织在智铸中被构建和运营，工作在晶格中基于企业系统、数据、知识与业务能力展开。

- 晶格不是普通 OA，也不是又一个办公套件：它不替代 ERP、MES、OA，而是连接这些已有资源，形成可复用的工作能力。
- 智铸不是「数字员工管理后台」：它是智能组织的运营管理平台，覆盖数字岗位、数字员工与数字团队的构建与运营。

把企业业务系统接到「能用」，属于晶格的工作能力，见 [LATTICE（晶格）](https://github.com/3TDL/lattice)。

## 本组织公开内容说明

公开仓库是产品介绍与文档门面，并托管官方桌面客户端安装包与版本说明。企业私有化交付可按约定办理源码备案，以保障客户安全。**源码备案不是开源**，也不会把商业源码放到公开 GitHub。

## 私有化部署

支持私有化部署。官网写明的交付模式包括：公有云 + 机构准入密钥、混合云独立业务主机、全栈独立专享托管、工业本地 / 内网私有化。私有化部署下，业务数据可完全留在客户自有环境。

## 如何开始

- 官网：[https://www.3tdl.cn/](https://www.3tdl.cn/)（English：[https://www.3tdl.cn/en/](https://www.3tdl.cn/en/)）
- 桌面客户端「3TDL」（当前版本 **1.0.13**，macOS Apple 芯片 `.dmg`，Windows x64 便携版 `.exe`）：
  - [GitHub Release v1.0.13](https://github.com/3TDL/desktop/releases/tag/v1.0.13)
  - 官方源：[3TDL-1.0.13-arm64.dmg](https://dl.3tdl.top/3TDL-1.0.13-arm64.dmg)、[3TDL-1.0.13.exe](https://dl.3tdl.top/3TDL-1.0.13.exe)
  - 安装后，自动更新仍走官方源 `https://dl.3tdl.top`，不以 GitHub Releases 作为自动更新源
  - 当前构建尚未完成代码签名与 macOS 公证，首次打开可能被系统拦截；请以官网或 Release 说明为准。说明见 [`desktop`](https://github.com/3TDL/desktop)
- 在线工作台（自助，无需填表）：
  - Lattice：[https://lattice.3tdl.top](https://lattice.3tdl.top)
  - Forge：[https://js.3tdl.top](https://js.3tdl.top)
- 联系：见[官网联系页](https://www.3tdl.cn/contact/)；微信 `T3DLVision`

如需私有化部署、源码备案或商务沟通，请通过官网或微信联系。

---

## English

# 3TDL

**The intelligent organization**  
Work capability and organizational operations, together

3TDL (Transform · Together · Trust) builds an intelligent organization that can enter real business loops.

**LATTICE** is the intelligent work platform for an intelligent organization, connecting enterprise systems, data, knowledge, and business capabilities. **FORGE** is the operating platform for an intelligent organization, for building and operating digital positions, digital employees, and digital teams. Together they form an enterprise intelligent organization. One desktop client, “3TDL”, signs you into both. When needed, Forward Deployed Engineering (FDE) can embed this in real operations, and data can stay in your environment.

This organization publishes product documentation and a public facade, plus official desktop-client installers. It does **not** include commercial source code and does not provide source-based install or self-serve deployment packages. This is not an open-source project.

## Two products, one boundary

| Product | Role | Public repository |
| :--- | :--- | :--- |
| **LATTICE** | The intelligent work platform: connect enterprise systems, data, knowledge, and business capabilities | [`lattice`](https://github.com/3TDL/lattice) |
| **FORGE** | The operating platform: build and operate digital positions, digital employees, and digital teams | [`forge`](https://github.com/3TDL/forge) |
| **Desktop client “3TDL”** | One login into Lattice and Forge | [`desktop`](https://github.com/3TDL/desktop) |

**FORGE runs the organization; LATTICE runs work capability.** The organization is built and operated in Forge; work runs in Lattice on the enterprise’s systems, data, knowledge, and business capabilities.

- Lattice is not conventional OA, and it is not another office suite. It does not replace ERP, MES, or OA; it connects those existing resources into reusable work capability.
- Forge is not merely an admin console for digital employees. It is the operating platform for an intelligent organization: building and operating digital positions, digital employees, and digital teams.

Connecting business systems so they are usable is a Lattice work capability; see [LATTICE](https://github.com/3TDL/lattice).

## What these public repositories are

Public repositories here are a product and documentation facade, and they host official desktop-client installers and release notes. Source-code filing may be arranged as agreed for private-deployment customers, to help protect customer security. **Source-code filing is not open source**, and commercial source code is not placed on public GitHub.

## Private deployment

Private deployment is supported. The official website describes four delivery modes: public cloud with an enterprise Org-Key, hybrid dedicated host, full-stack dedicated hosting, and industrial on-premise / intranet. In a private deployment, business data can remain entirely in the customer’s own environment.

## Get started

- Official site: [https://www.3tdl.cn/en/](https://www.3tdl.cn/en/) (Chinese: [https://www.3tdl.cn/](https://www.3tdl.cn/))
- Desktop client “3TDL” (current version **1.0.13**; macOS Apple silicon `.dmg`, Windows x64 portable `.exe`):
  - [GitHub Release v1.0.13](https://github.com/3TDL/desktop/releases/tag/v1.0.13)
  - Official source: [3TDL-1.0.13-arm64.dmg](https://dl.3tdl.top/3TDL-1.0.13-arm64.dmg), [3TDL-1.0.13.exe](https://dl.3tdl.top/3TDL-1.0.13.exe)
  - After install, auto-update still uses the official source `https://dl.3tdl.top`, not GitHub Releases
  - Current builds are not yet signed or notarized, so the OS may block the first launch. Follow the website or Release notes. See [`desktop`](https://github.com/3TDL/desktop)
- Online workbenches (self-serve, no form):
  - Lattice: [https://lattice.3tdl.top](https://lattice.3tdl.top)
  - Forge: [https://js.3tdl.top](https://js.3tdl.top)
- Contact: the [contact page](https://www.3tdl.cn/en/contact/); WeChat `T3DLVision`

For private deployment, source-code filing, or business inquiries, use the official site or WeChat.
