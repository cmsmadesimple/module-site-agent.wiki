## Choose the files you need

> [!WARNING]
> **SiteAgent is experimental. Use it with caution.**
>
> The optional News, LISE and MAMS packages distributed with SiteAgent contain **experimental third-party patches**. These patches do **not** come from the modules’ official developers. **Use at your own risk!**

Start with CMS Made Simple 2.2.20 or newer. Back up your database and module directories before upgrading an existing site. Try the upgrade on a copy first.

Choose the SiteAgent XML from **Assets** on the [SiteAgent release](https://github.com/cmsmadesimple/module-site-agent/releases) you want to install. The SiteAgent XML alone is enough for the core page tools. Use the module XML in Module Manager. GitHub’s source archives are repository snapshots.

## Optional module downloads

Download the XML for each module you need and upload it separately in **CMSMS → Module Manager**. News, LISE and MAMS are hosted on the [SiteAgent v0.6.0 release](https://github.com/cmsmadesimple/module-site-agent/releases/tag/v0.6.0). You can use those downloads without downgrading SiteAgent.

| Module | XML download | What it adds |
| --- | --- | --- |
| [[MAMS]] | [MAMS-1.2.3-siteagent.1.xml](https://github.com/cmsmadesimple/module-site-agent/releases/download/v0.6.0/MAMS-1.2.3-siteagent.1.xml) | Protected pages and membership commands. Requires CMSMSExt 1.5.4 and SmartyExt 1.0 or newer. |
| [[News]] | [News-2.51.15-siteagent.1.xml](https://github.com/cmsmadesimple/module-site-agent/releases/download/v0.6.0/News-2.51.15-siteagent.1.xml) | Authenticated article commands and a fix for published article URLs. |
| [[LISE]] | [LISE-1.5.8-siteagent.1.xml](https://github.com/cmsmadesimple/module-site-agent/releases/download/v0.6.0/LISE-1.5.8-siteagent.1.xml) | Commands for individual list instances and batch imports. |
| Backups | [Backups-1.1.0.xml](https://github.com/magalh/CMSMS-Backups/releases/download/v1.1.0/Backups-1.1.0.xml) (requires repository access) | Backup sets, verification, restore, deletion, restore history and schedules. Requires CmsJobManager 1.0.0 or newer. |

After installation, check that the module is active. In SiteAgent, enable the commands you need under **Group permissions** and review **My commands**. Refresh the assistant’s tool list. See [[Security]] for details.

**Backups** provides its own SiteAgent commands. The connected user needs **Manage Backups**. Start with `backups-list` and `backups-settings-get`. Restore and deletion require explicit confirmation and the revision returned by `backups-verify`. The built-in `db-dump` command works independently.

**Already using News, LISE or MAMS?** Each companion is a full module that replaces files in the existing module directory. Compare any customizations first. These are SiteAgent builds, separate from the upstream module releases. Module Manager displays `1.5.8-beta.2-siteagent.1` for LISE and `1.2.3-beta.2-siteagent.1` for MAMS. Those internal versions let CMSMS upgrade the existing LISE and MAMS `beta.1` builds. The News XML uses `2.51.15-siteagent.1` internally and can upgrade 2.51.14. If your installed version is equal or newer, stop and check compatibility before continuing.

## Set up a first account

1. Open **Module Manager** in the CMSMS admin area. Upload the SiteAgent XML and complete installation or upgrade. Install any needed companion separately and check its status.
2. In CMSMS **Group Permissions**, give an active group **Use SiteAgent**. Make sure your test account belongs to it and can access at least one page.
3. Open **Site Admin → Site Agent**. Ask an administrator to check that `pages_list` is available. If you have **My commands**, choose **Select none**, tick `pages_list` and click **Save my commands**. This affects only your account.
4. Follow [[Connection]], then check the returned page list against CMSMS.

**Using 0.6.2?** The **MCP commands** tab controls every account. Avoid clearing the shared list for a personal test. Use a development copy for a restricted first run.

**Upgrading to the four-tab layout?** The saved site selection becomes the **Site-wide limit**. Groups and users inherit it until you customize their lists. Only CMSMS Administrators can edit **Group permissions** and **Media settings**. Review any users who previously managed these settings through **Manage SiteAgent Commands** alone. See [[Security]].
