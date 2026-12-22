<div align="center">

<h1>AI Preprocessing Assistant</h1>

<p>
developed and maintained by
<a href="https://www.initmax.com"><img alt="initMAX" src="./.readme/logo/initmax-logo-framed.svg" height="22" valign="middle"></a>
and community
</p>

<p><strong>Stop guessing at preprocessing steps. Show the assistant one raw value and it writes the chain for you.</strong><br>
It reads the item you are editing and the value the host actually returned, asks what you want out of it, and then fills the Preprocessing tab in - steps, parameters, custom-on-fail and type of information included.</p>

<p>
<img src="./.readme/badge/zabbix.svg" alt="Zabbix 6.0-8.0">
<img src="./.readme/badge/version.svg" alt="version 2.3.11">
<img src="./.readme/badge/php.svg" alt="PHP 7.4+">
<img src="./.readme/badge/pro.svg" alt="PRO commercial">
<img src="./.readme/badge/gpg.svg" alt="GPG signed">
</p>

<p>
<a href="#what-you-can-build"><strong>Features</strong></a> &nbsp;·&nbsp;
<a href="#examples"><strong>Examples</strong></a> &nbsp;·&nbsp;
<a href="#install"><strong>Install</strong></a> &nbsp;·&nbsp;
<a href="#free-vs-pro"><strong>FREE vs PRO</strong></a> &nbsp;·&nbsp;
<a href="https://portal.initmax.com"><strong>Portal</strong></a> &nbsp;·&nbsp;
<a href="https://www.initmax.com/wiki/ai-preprocessing-assistant/"><strong>Docs</strong></a>
</p>

<br>

<img src="./.readme/screen/01-overview.png" width="880" alt="The assistant works inside the Zabbix preprocessing test dialog and guides the operator from a real input value to a usable transformation.">

</div>

---

## Why AI Preprocessing Assistant

Preprocessing is where most Zabbix items are won or lost, and it is fiddly: a JSONPath here, a regex there, a multiplier, a "discard unchanged with heartbeat", and a custom-on-fail branch for the day the device answers something else. Working it out from the documentation takes longer than collecting the value did.

This module puts an assistant next to the item you are already editing. It knows the item's configuration and the raw value the host just returned, so the conversation starts from your data rather than from a blank prompt - and when you are happy with what it proposes, one button writes the steps into the form. You still review and save them yourself; nothing is stored until you press Update.

## What you can build

<table>
<tr>
<td width="50%" valign="top">

**Starts from the real value**
Press *Get value* and the assistant sees exactly what the host returned, together with the item's key, type and value type.

</td>
<td width="50%" valign="top">

**Asks what you want**
It opens by asking for the desired outcome - a unit, a range, a field out of a JSON blob - instead of assuming.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Writes the chain into the form**
*Add preprocessing* clears the existing steps and fills in the proposed ones, with parameters, custom-on-fail and error handling.

</td>
<td width="50%" valign="top">

**Sets the type of information**
A chain that turns text into a number is worthless if the item is still a character item, so the assistant sets that too.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Your model, your endpoint**
OpenAI with a model you pick, or any OpenAI-compatible endpoint you host yourself.

</td>
<td width="50%" valign="top">

**Your prompts**
The shipped system role and first prompt are both editable on the settings page - tune the house style once, for everyone.

</td>
</tr>
</table>

## Examples

<table>
<tr>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/02-item-form.png" alt="Item form"><br><small><b>Item form</b> - The highlighted AI Preprocessing Assistant button is available directly on the item preprocessing tab.</small></td>
</tr>
</table>

## Configuration

Everything lives on one page - **Administration → AI General → AI Preprocessing Assistant**.

Changing the model keeps the saved API key. While editing, switching between providers and back restores each provider's entered key without copying it to another provider. Settings are saved only when you press **Update**; another hosted provider requires its own key.

Pick the service (OpenAI, or a custom OpenAI-compatible endpoint), paste the API key, choose the model, and edit the two prompts if you want to. *Add language to system role* tells the model to answer in each user's own Zabbix display language.

<div align="center">
<img src="./.readme/screen/06-settings.png" width="440" alt="AI Preprocessing Assistant configuration">
</div>

## Install

**PRO** ships as **GPG-signed `deb` / `rpm` packages** for native installations and **RSA-signed Alpine `apk` packages** for Docker frontends, from the initMAX repository. Use `apt` / `dnf` / `zypper` for native installation and updates.

Running the Zabbix frontend in Docker? The **Docker** tab of the Portal installer prepares the Dockerfile block and build command for your edition. Alpine APK is the recommended method; DEB/RPM are also available for matching base images, or use a manual ZIP installation in a persistent volume. For package updates, rebuild your frontend image and recreate the container.

### Easiest way - the guided installer on the Portal

Open the product page, pick your **OS** and **edition**, and copy the ready-made command. FREE is fully public (no login); PRO fills in your token once you sign in. There's a feedback box right there too.

<div align="center">
<a href="https://portal.initmax.com/catalog/zabbix-ai-preprocessing-assistant#how-to-install"><img src="./.readme/screen/portal-installer.png" width="100%" alt="Guided installer on the initMAX Portal - click to open"></a>
</div>

<p align="center"><a href="https://portal.initmax.com/catalog/zabbix-ai-preprocessing-assistant#how-to-install"><strong>→ Open the installer on the Portal</strong></a></p>

Prefer a plain archive? Every release also ships as a **ZIP**, downloadable from the portal once you sign in - handy for offline or manual installs.

The module is enabled automatically during the package installation - verify it in **Administration → General → Modules**. Done.

## FREE vs PRO

This product has **one edition**. There is no free build: the whole module is the paid capability, so there is nothing to gate and nothing to compare against.

| Feature | PRO |
| ---------------------------------------------------------- | :----: |
| Assistant on the item form, started from the item's real value | ✅ |
| Writes the proposed preprocessing steps into the form | ✅ |
| Sets custom-on-fail and error handling per step | ✅ |
| Sets the item's type of information to match the chain | ✅ |
| OpenAI, or any OpenAI-compatible endpoint of your own | ✅ |
| Editable system role and first prompt | ✅ |
| Answers in each user's own Zabbix display language | ✅ |
| One package for Zabbix 6.0 - 8.0 | ✅ |
| Localised into all 27 Zabbix display languages | ✅ |
| High availability ready | ✅ |
| Licence | [Commercial](./LICENSE-PRO.md) |

## Requirements

|              |                                                              |
| ------------ | ------------------------------------------------------------ |
| **Zabbix**   | 6.0 · 6.2 · 6.4 · 7.0 · 7.2 · 7.4 · 8.0 - one package covers all |
| **PHP**      | 7.4 or newer                                                 |
| **OS**       | Debian/Ubuntu · RHEL/Rocky/Alma/Oracle/Amazon · SUSE; Alpine APK for Docker frontends |
| **Editions** | PRO (token-gated repo) - there is no free edition                  |
| **Permissions** | Super admin to configure it; Admin or Super admin to use it on an item |
| **AI service** | An OpenAI API key, or an OpenAI-compatible endpoint you run yourself |
| **Outbound access** | The **Zabbix frontend** calls the configured endpoint, so it is the frontend host that needs to reach it, not the operator's workstation |
| **Languages** | All 27 Zabbix display languages - the module follows each user's own language setting |
| **High availability** | Ready. The configuration lives in the Zabbix database, not on the frontend node - install it on every node of an HA cluster and any node can serve it |

### Across Zabbix versions

One package carries both module trees and installs the right one for the frontend it finds - Zabbix accepts the older manifest format only below 6.4 and the newer one only from 6.4 up. Upgrading Zabbix under an installed module switches trees on its own; the module's settings are untouched.

The assistant, its settings page and the dialog it opens are the same on all six versions - same fields, same labels, same order. What differs is the frontend's own furniture, and none of it costs you a capability:

- Up to Zabbix 6.4 the item form is a **page** (`items.php`); from 7.0 it is a modal dialog. The assistant button sits with the form's own buttons either way.
- From Zabbix 7.0 the assistant is on the **item prototype** form too; up to 6.4 prototypes are edited on a separate legacy page it does not attach to.
- On Zabbix 6.0 the settings page has no documentation link in its header, because that frontend's page shell has nowhere to put one. Zabbix added it in 6.2.

Apart from the item prototype form on 6.0 - 6.4, there are no capabilities left out on any supported version.

### A note on where the key goes

Every call to the AI service is made by the **Zabbix frontend**, through the module's own chat action: the browser posts the conversation there and receives the streamed answer back. The API key stays on the server - it is never written into the item page, the settings page shows only a mask, and only a Super admin can reveal it there. Admins can use the assistant but cannot read or change the key; users below Admin do not get the assistant at all.

## Support &amp; links

- **[Documentation / Wiki](https://www.initmax.com/wiki/ai-preprocessing-assistant/)**
- **[Product page](https://www.initmax.com/product/ai-preprocessing-assistant/)**
- **[Portal](https://portal.initmax.com)** - downloads, tokens, support tickets
- **[support@initmax.com](mailto:support@initmax.com)**

## Supported AI models

<!-- AI-MODELS:START - generated by check-ai-backends.py, do not edit -->

Choose a provider in the product settings, then one of the models below. _Custom_ accepts any OpenAI-compatible endpoint (you supply the model name)._

- **OpenAI**: GPT-6.3 Astra, GPT-6.3 Astra-healthcare, GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.2 Astra-healthcare, GPT-6.2 Sol-healthcare, GPT-6.1 Sol, GPT-6.1 Terra, GPT-6.1 Sol-healthcare, GPT-6.1 Terra-healthcare, GPT-6 Astra, GPT-6 Luna, GPT-6 Sol, GPT-6 Astra-healthcare, GPT-6 Luna-healthcare, GPT-5.6 Luna, GPT-5.6 Sol, GPT-5.6 Terra, GPT-5.5, GPT-5.5 Pro, GPT-5.4, GPT-5.4 Mini, GPT-5.4 Nano, GPT-5.4 Pro
- **Gemini**: Gemini Flash (latest), Gemini Pro (latest), Gemini Flash Lite (latest), Gemini 4 Argon, Gemini 4 Carbon, Gemini 4 Hydrogen, Gemini 4 Neon, Gemini 4 Helium, Gemini 3.8 Flash, Gemini 3.7 Flash, Gemini 3.6 Flash, Gemini 3.5 Flash, Gemini 3.5 Flash Lite, Gemini 3.1 Flash Lite, Gemini 3 Flash, Gemini 2.5 Pro, Gemini Nano Banana 2.1, Gemini Decision 1, Gemini Nano Banana 3, Gemini Decision 2, Gemini Helium
- **Claude (Anthropic)**: Claude Opus 5.6, Claude Sonnet 5.6, Claude Opus 5.5, Claude Sonnet 5.5, Claude Haiku 5.5, Claude Fable 5.2, Claude Fable 5.1, Claude Opus 5, Claude Sonnet 5, Claude Opus 4.8, Claude Sonnet 4.6, Claude Haiku 4.5
- **Custom**: any OpenAI-compatible endpoint
<!-- AI-MODELS:END -->

---

<div align="center">
<sub>PRO: <a href="./LICENSE-PRO.md">commercial</a> &nbsp;·&nbsp; © 2021-2026 initMAX s.r.o.</sub>
</div>
