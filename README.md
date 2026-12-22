# Valcom V-9972 Zoom Phone Setup Guide

Set up a Valcom V-9972 Universal Paging Interface on Zoom Phone with Generic SIP. This walkthrough uses an IP6000 head unit and VIP-102B. The annotated screenshots show where each Zoom value goes, using examples in place of private settings.

[Read the web guide](https://jakegold1647.github.io/valcom-zoom-phone-guide/) · [Jump to the annotated screenshots](#zoom-to-valcom-at-a-glance) · [Printable guide (PDF)](guide.pdf) · [Editable copy (Word)](guide.docx) · [Full-size field map (PNG)](assets/zoom-to-valcom.png)

**Quick check for “Not available” or “No Answer”**

- **If the V-9972 won’t register**, enter Zoom’s full **User Name** in **Phone Number** and **Authorization ID** in **Authentication Name**. The short extension belongs in **Caller ID Number**.
- **If Zoom shows Online but the unit just rings**, check that **Night Ring** is off for voice calls.
- **If the call connects but you only hear a click**, check [Paging Mode and the gateway license](#3-check-how-the-unit-hands-off-the-call) for this IP setup.

## How the two devices work together

**Think of the IP6000 like a RUCKUS SmartZone controller.** The V-9972 is like the access point you want to manage. Open the device manager on the head unit, select the V-9972, edit its settings and push the update to that one device.

| What you need | What it does in this setup |
|---|---|
| [IP6000 head unit](https://www.valcom.com/vlc-product/ip6000-communication-software-hardware-package/) | Its Windows desktop runs [VIP-102B](https://www.valcom.com/vip-set-up-tool/), the device manager you use to send settings to the V-9972. |
| [Valcom V-9972](https://www.valcom.com/vlc-product/universal-paging-interface/) | This box signs in to Zoom Phone. When someone dials the paging extension, it answers and passes audio to your existing Valcom system. |

Only the V-9972 registers with Zoom in this configuration.

## 1. Find the V-9972 from the head unit

- Check power and Ethernet on the V-9972. Find the **MAC address** on its label. You’ll match this hardware ID in both Valcom and Zoom.
- In a browser, open the IP6000’s management address. Sign in to the **102B** desktop and open **VIP-102B**. Expand **Universal Page Interface** on the left and select the matching MAC.
- **Missing from the list?** Use [Communications → Scan Missing Devices](https://www.valcom.com/wp-content/uploads/2025/12/VIP-102B-Reference-Manual-09112025.pdf#page=29) and check again.
- Select the V-9972 and click **Communications → Scan Single Device**. Stop if warned of unsaved edits. Back up the current settings privately with **File → Save Snapshot As**.

## 2. Get the right account from Zoom

In **Zoom Admin Center**, go to **Product configuration → Phone system → Phones & Devices**. Under **Assigned**, find the same MAC and check the extension people should dial.

**If you’re adding the device for the first time**, click **Add**, enter a name and the MAC, set **Device Type** to **Other**, assign it to the intended Zoom Phone user and save. If **Other** is missing, ask Zoom Support to enable [Generic SIP](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0061431). Zoom treats this setup as unsupported.

Open **Profile → Actions → Provision**. Have an authorized admin review the terms. Keep **SIP Account 1** open beside VIP-102B. It contains the device password, so keep it private.

## 3. Check how the unit hands off the call

In VIP-102B, select the V-9972. For this IP setup, choose [System → Paging Mode → Valcom](https://www.valcom.com/wp-content/uploads/2025/12/VIP-102B-Reference-Manual-09112025.pdf#page=95). This sends audio to the Valcom IP system. If the unit feeds an analog amplifier, leave its mode alone.

**Can’t select Valcom?** Check [Summary → Valcom Gateway Option](https://www.ipphone-warehouse.com/content/pdf/Valcom/valcom-v-9972-configuration-guide.pdf#page=13) on the V-9972’s own web page. The **L9972-2** license unlocks this mode. Zoom can show **Online** even when this option is missing.

## Zoom to Valcom at a glance

Match each numbered arrow to the same number on the V-9972. These screenshots show example settings with private values removed. Use the values from your own Zoom account.

![Zoom SIP Account 1 rows. SIP Domain goes to Realm and the primary server. Split Outbound Proxy into host and port. User Name goes to Phone Number. Authorization ID goes to Authentication Name.](assets/zoom-fields.png)

![Valcom SIP 1. The Zoom SIP password goes in Secret. The short extension goes in Caller ID Number. The example shows SRTP enabled and Night Ring cleared.](assets/valcom-sip.png)

## 4. Match the Zoom and Valcom fields

On the IP6000 desktop, select the same V-9972 in VIP-102B and open [SIP → 1](https://www.valcom.com/wp-content/uploads/2025/12/VIP-102B-Reference-Manual-09112025.pdf#page=115).

**Example** — Say people dial **4321** to page. It’s tempting to type 4321 in **Phone Number**. That field takes Zoom’s full **User Name**. People still dial 4321.

| Valcom field | What to enter | Why |
|---|---|---|
| Phone Number | Full Zoom **User Name** | The address the unit answers. |
| Authentication Name | Zoom **Authorization ID** | The ID Zoom checks at sign-in. |
| Secret | Device SIP password | Pairs with the Authorization ID. |
| Caller ID Number | Short extension, e.g. **4321** | Sets caller ID. Zoom controls which extension rings. |
| Realm | Zoom **SIP Domain** | Identifies the login domain. |
| SIP Servers → Primary | Same **SIP Domain** | Tells the unit where to register. |
| Outbound Proxy | Hostname before the colon | Zoom’s server for call setup. |
| Outbound Port | Number after the colon | The port on that server. |

**Proxy example** — Split `proxy.example.org:5091` into `proxy.example.org` and `5091`. Use the values Zoom gives you. In this example, the primary server and local SIP ports both stay at **5061**.

- Check **Register** so the V-9972 tells Zoom it’s available.
- Set **Transport** to **TLS** for both **Accept** and **Originate**. TLS 1.2 protects call setup.
- Enable **SRTP** and require media encryption to protect the voice audio.
- Clear [Night Ring](https://www.ipphone-warehouse.com/content/pdf/Valcom/valcom-v-9972-configuration-guide.pdf#page=11). When enabled, the unit rings and leaves the call unanswered.

## 5. Push the settings to the V-9972

Use an approved window with backup paging available. The restart briefly interrupts service.

- Click **Apply** to save your edits in VIP-102B. The V-9972 still has its old settings.
- Select the V-9972. Click [Communications → Update Single Device](https://www.valcom.com/wp-content/uploads/2025/12/VIP-102B-Reference-Manual-09112025.pdf#page=31) to push the edits.
- Confirm the restart for that unit only. If you deferred it, **Reset Single Device** reboots the V-9972 with the new settings.

## 6. Check the connection

**Before calling**, look for **Registered** in VIP-102B under **SIP → Status** and **Online** in Zoom. If they disagree after refreshing, recheck the MAC, both IDs and the proxy port.

**A call can broadcast immediately.** During an approved test, dial the extension from Zoom Phone. Check [Phone system → Logs → Calls](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0057865). For **No Answer**, check Night Ring and the extension assignment. If the V-9972 answered but you only heard a click, revisit step 3.
