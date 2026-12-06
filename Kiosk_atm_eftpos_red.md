# Field Operations Technical Index (`/field_ops`)

> [!CAUTION]
> **Field & Hardware Safety Guardrails (Pre-Entry)**
>
> * **PCI-PTS / EPP Tamper Meshes:** Never pry bezels, loosen rear mounting studs, or drop ATMs' Encrypting PIN Pads (EPPs) or EFTPOS terminals (`QT720`, `UT430`, `Move/5000`, `V240m`, `A920`). Active tamper switches immediately zeroize DUKPT/Master-Session keys, requiring a depot reload or dual-custody key ceremony.
> * **Mechanical Interlocks & Pinch Points:** On ATMs and vending machines, always power down or engage the hardware service switch before clearing jammed notes or jammed spirals; stepper motors re-home violently upon `DEVICE RESET` or cabinet door closure.
> * **Host & SAF Settlement State:** Before forcing a warm reboot, configuration reload, or key initialization on EFTPOS terminals or unattended payment readers, verify and flush any pending Store-and-Forward (SAF) transactions to avoid orphaned batches.
> * **MDM & Kiosk Persistence:** Breaking out of an Android Device Owner or Windows Assigned Access shell does not remove the underlying policy; timeouts or reboots automatically re-arm the customer-facing kiosk shell.

---

## Table of Contents

* [ATMs (`/field_ops/atm`)](#atms-field_opsatm)
  * [Hyosung](#hyosung)
  * [Genmega](#genmega)
  * [Triton](#triton)
  * [NCR](#ncr)
  * [Diebold Nixdorf](#diebold-nixdorf)
  * [Puloon / Esprit](#puloon--esprit)
  * [Hantle](#hantle)
  * [GRGBanking](#grgbanking)
* [EFTPOS (`/field_ops/eftpos`)](#eftpos-field_opseftpos)
  * [Quest Payment Systems](#quest-payment-systems)
  * [Ingenico](#ingenico)
  * [Verifone](#verifone)
  * [PAX](#pax)
  * [Tyro & Linkly](#tyro--linkly)
* [Kiosks & Vending (`/field_ops/kiosk`)](#kiosks--vending-field_opskiosk)
  * [Android Kiosks](#android-kiosks)
  * [Windows Kiosks](#windows-kiosks)
  * [Vending Systems](#vending-systems)
* [Master Entry & Reset Quick-Reference Matrix](#master-entry--reset-quick-reference-matrix)

---

## ATMs (`/field_ops/atm`)

### Hyosung

* **Models:** `1800SE`, `2700CE`, `Halo / Halo II`, `MX2800SE`, `Force (2800T)`, `5000CE / 5200`
* **Entry:**
  * **EPP:** `ENTER -> CLEAR -> CANCEL -> 1 -> 2 -> 3`
  * **Rear-Load / FI:** Flip physical `IN SUPERVISOR` toggle switch on rear/upper logic chassis
* **Exit:** Press `CANCEL` repeatedly until prompt: `"DO YOU WANT TO EXIT?" -> ENTER` (or flip `SUPERVISOR` switch `OFF`)
* **Defaults:** Master: `555555` | Operator: `111111` | Service: `222222` | KeyMgmt (PCI 3.0 EPP): `000000` (or dual `111111 / 222222`)
* **Menus:**
  * `/menu/cash_replen`: `OP MAIN -> SETTLEMENT -> ADD CASH -> [Select Cassette A/B/C/D] -> Enter Note Count + ENTER -> APPLY`
  * `/menu/settlement`: `OP MAIN -> SETTLEMENT -> TRIAL CASSETTE TOTAL (view/print) | DAY CLOSE / CASSETTE TOTAL (prints & zeroes counters)`
  * `/menu/diagnostics`: `OP MAIN -> DIAGNOSTICS -> CDU (Dispense Test / Sensor Check) | MCR (Card Reader) | SPR (Receipt Printer) | MODEM/TCP-IP`
  * `/menu/device_reset`: `OP MAIN -> Press CLEAR on EPP (soft-resets CDU/SPR error state) OR DIAGNOSTICS -> CDU -> INITIALIZE`
  * `/menu/keys_sec`: `OP MAIN -> HOST SETUP -> KEY MANAGEMENT -> EDIT KEY (Master/Working/MAC) | SYSTEM SETUP -> CHANGE PASSWORD`

### Genmega

* **Models:** `Onyx`, `Onyx-W`, `GT3000`, `GT5000`, `C6000`, `Universal Kiosk` (AP: Standard Retail / WinCE / Android-bridged builds)
* **Entry:**
  * **Standard AP:** `EPP CLEAR -> ENTER -> CLEAR -> 1 -> 2 -> 3`
  * **Alt / Legacy AP Builds:** `ENTER -> CLEAR -> CANCEL -> 1 -> 2 -> 3` OR hold `CLEAR + ENTER` for 3 sec
  * **Touchscreen Models (`Onyx-W` / `GT5000`):** Tap bottom-left or top-right hidden corner 3x, or use EPP sequence above
* **Exit:** Press `CANCEL` to return to root `OPERATOR MENU` -> Select `EXIT TO SERVICE` (or press `CANCEL` at root)
* **Defaults:** Master: `555555` | Operator: `111111` | Service: `222222` (Legacy Tranax-lineage builds: `000000` or `123456`)
* **Menus:**
  * `/menu/cash_replen`: `OPERATOR MENU -> CASSETTE MANAGEMENT -> ADD CASSETTE -> Select [CASSETTE 1-4] -> Input Added Bills + ENTER -> APPLY`
  * `/menu/settlement`: `OPERATOR MENU -> JOURNAL / REPORTS -> TRIAL BALANCE (non-zeroing) | DAY TOTAL / CLOSE (prints receipt & clears totals)`
  * `/menu/diagnostics`: `OPERATOR MENU -> DIAGNOSTICS -> DISPENSER (Test Dispense / Bill Count / Thickness Sensor) | PRINTER | CARD READER | HOST PING`
  * `/menu/device_reset`: `OPERATOR MENU -> DIAGNOSTICS -> DISPENSER -> RESET / INITIALIZE (or press CLEAR at OPERATOR MENU root on newer APs)`
  * `/menu/keys_sec`: `OPERATOR MENU -> HOST SETUP -> KEY MANAGEMENT -> ENTER MASTER KEY (Part A / Part B XOR) | SYSTEM SETUP -> PASSWORD SETUP`

### Triton

* **Models:** `RL1600`, `RL2000`, `RL5000`, `Traverse`, `ARGO 7 / 12 / 15 / FT` (AP: X2 / XScale / Windows CE / Linux Triton Core)
* **Entry:**
  * **Standard Keypad (`RL`/`Traverse`):** Press `CLEAR + ENTER` simultaneously (or `CTRL/FN + 1`), then enter User ID + PIN
  * **ARGO / Touchscreen AP:** Tap upper-left or lower-right screen bezel corner (or press `F1` / `CANCEL + ENTER`) -> Management Login
  * **Rear-Load (`RL5000`):** Open upper cabinet -> Toggle physical `SERVICE / SUPERVISOR` switch
* **Exit:** Root Management Screen -> Softkey `EXIT` or `RETURN TO SERVICE` (ensure rear switch is set to `NORMAL`)
* **Defaults:** Admin/Master: `123456` (or `000000`) | Operator: `111111` | Service: `222222` | Key Entry: Dual-custody `000000 / 111111`
* **Menus:**
  * `/menu/cash_replen`: `MANAGEMENT -> CASSETTE FUNCTIONS -> ADD CASSETTE (or REPLENISH) -> Select Cassette -> Enter Bills Added -> ENTER -> APPLY`
  * `/menu/settlement`: `MANAGEMENT -> REPORTS / TOTALS -> PRINT TRIAL TOTALS | CLOSE CASSETTE / DAY CLOSE (prints audit & resets counters)`
  * `/menu/diagnostics`: `MANAGEMENT -> DIAGNOSTICS -> DISPENSER -> PURGE / TEST DISPENSE / SENSOR STATUS | CARD READER | PRINTER | COMMUNICATIONS`
  * `/menu/device_reset`: `MANAGEMENT -> DIAGNOSTICS -> DISPENSER -> RESET DISPENSER (or SYSTEM -> WARM REBOOT)`
  * `/menu/keys_sec`: `MANAGEMENT -> SECURITY / ENCRYPTION -> KEY MANAGEMENT -> LOAD MASTER KEY / TDES | USER MANAGEMENT -> CHANGE PIN`

### NCR

* **Models:** `SelfServ 22`, `25`, `27`, `32`, `34`, `80-Series` (AP: APTRA Advance NDC / XFS Supervisor)
* **Entry:**
  * **Front/Rear-Load:** Open fascia/cabinet -> Flip physical `SERVICE / SUPERVISOR` toggle switch from `NORMAL` to `SUPERVISOR` (Fascia touchscreen/operator panel automatically switches from Customer Screen to APTRA Supervisor Menu)
* **Exit:** Exit active Supervisor sub-menus -> Flip physical `SERVICE / SUPERVISOR` switch back to `NORMAL` (auto-initializes XFS)
* **Defaults:** APTRA Supervisor PIN: `1234` or `0000` (site-configured via NCR SysApp) | Windows OS/Service: local admin / encrypted token
* **Menus:**
  * `/menu/cash_replen`: `SUPERVISOR -> REPLENISH -> CASH DISPENSER -> [REPLENISH CASSETTES] -> Set Type 1-4 Counts -> [CLEAR REJECT/PURGE] -> [PRINT/APPLY]`
  * `/menu/settlement`: `SUPERVISOR -> COUNTERS / TOTALS -> [PRINT COUNTERS] -> [CLEAR COUNTERS] (or STANDARD CASH -> SETTLE)`
  * `/menu/diagnostics`: `SUPERVISOR -> DIAGNOSTICS (or SysApp) -> [CASH DISPENSER] (Test Cash / Sensor Read) | [CARD READER] | [RECEIPT PRINTER] | [EPP]`
  * `/menu/device_reset`: `SUPERVISOR -> DEVICE CONTROL (or DIAGNOSTICS) -> Select Module -> [RESET / RE-INITIALIZE]`
  * `/menu/keys_sec`: `SUPERVISOR -> SECURITY / KEY MANAGEMENT -> [REMOTE KEY LOAD (RKL)] or [MANUAL KEY ENTRY] (Dual-Custody Split Key)`

### Diebold Nixdorf

* **Models:** `DN Series (100/200/400)`, `Opteva (520/560/720)`, `ProCash / Wincor (2050xe/2100xe/280)` (AP: Agilis / ProBase / Vynamic)
* **Entry:**
  * **Opteva / DN (Agilis):** Open upper fascia/rear door -> Turn physical `KEYSWITCH` or flip `MAINTENANCE/SUPERVISOR` toggle
  * **ProCash / Wincor (ProBase/Vynamic):** Press `SOP` (Service Operator Panel) button inside top chassis -> Loads T/SOP GUI
* **Exit:** `T/SOP` or `Agilis Menu` -> Select `[EXIT SOP / RETURN TO NORMAL]` -> Return physical keyswitch/toggle to `NORMAL`
* **Defaults:** Agilis / T/SOP Operator: `1234` or `000000` (Hardware keylock/smartcard required on FI builds; no static factory backdoor)
* **Menus:**
  * `/menu/cash_replen`: `SOP / SUPERVISOR -> CASH MANAGEMENT (or CASSETTE EXCHANGE) -> [EXCHANGE / ADD] -> Input Note Counts per Cassette -> [EMPTY REJECT] -> [CONFIRM]`
  * `/menu/settlement`: `SOP / SUPERVISOR -> COUNTERS / BALANCING -> [PRINT COUNTERS] -> [CLEAR / END OF DAY]`
  * `/menu/diagnostics`: `T/SOP -> DEVICE TEST / DIAGNOSTICS -> [CMD / RM3 (Dispenser/Recycler)] -> [SELF TEST / SENSOR CHECK] | [IDCU (Card)] | [TP (Printer)]`
  * `/menu/device_reset`: `T/SOP -> DEVICE CONTROL -> Select Faulted Module (CMD/IDCU/EPP) -> [RESET / INITIALIZE]`
  * `/menu/keys_sec`: `T/SOP -> SECURITY / CRYPTO -> [EPP KEY LOADING] (Local Dual-Control or RKL Certificate Verification)`

### Puloon / Esprit

* **Models:** `Esprit`, `Sirus`, `LCDM-1000/2000/4000` kiosk modules (AP: Puloon Retail AP / WinCE)
* **Entry:**
  * **Standard Keypad:** `EPP ENTER -> CLEAR -> CANCEL -> 1 -> 2 -> 3`
  * **Alt Esprit Builds:** `CLEAR -> ENTER -> CLEAR -> 1 -> 2 -> 3` (or internal rear `SERVICE` push-button)
* **Exit:** Press `CANCEL` to return to root menu -> Select `[EXIT]` or press `CANCEL` again to resume Customer Screen
* **Defaults:** Master: `555555` (or `000000`) | Operator: `111111` | Service: `222222`
* **Menus:**
  * `/menu/cash_replen`: `OPERATOR MENU -> CASH MANAGEMENT -> CASSETTE SET -> Select Cassette -> Enter Note Count + ENTER -> SAVE/APPLY`
  * `/menu/settlement`: `OPERATOR MENU -> REPORT / TOTAL -> TRIAL TOTAL (view) | DAY CLOSE / CLEAR TOTAL (prints receipt & zeroes)`
  * `/menu/diagnostics`: `OPERATOR MENU -> DIAGNOSTICS -> DISPENSER TEST (Feed/Sensor Check) | PRINTER TEST | CARD READER | COMM TEST`
  * `/menu/device_reset`: `OPERATOR MENU -> DIAGNOSTICS -> DISPENSER -> INITIALIZE (or press CLEAR at root menu)`
  * `/menu/keys_sec`: `OPERATOR MENU -> HOST SETUP -> KEY MANAGEMENT (Master/Working Key) | SYSTEM -> PASSWORD CHANGE`

### Hantle

* **Models:** `Tranax MBS5000`, `C4000`, `1700W`, `X4000` (shares legacy Tranax/Genmega AP lineage)
* **Entry:**
  * **Standard Keypad:** `EPP CLEAR -> ENTER -> CLEAR -> 1 -> 2 -> 3`
  * **Legacy `1700W`/`C4000`:** Hold `CLEAR + ENTER` for 2 sec, or `ENTER -> CLEAR -> CANCEL -> 1 -> 2 -> 3`
* **Exit:** Press `CANCEL` repeatedly back to root -> Select `[EXIT]` (or press `CANCEL` at root prompt)
* **Defaults:** Master: `555555` (Legacy: `000000`) | Operator: `111111` | Service: `222222`
* **Menus:**
  * `/menu/cash_replen`: `OPERATOR FUNCTION -> CASSETTE MANAGEMENT -> ADD CASSETTE -> Select Cassette -> Enter Count + ENTER -> APPLY`
  * `/menu/settlement`: `OPERATOR FUNCTION -> JOURNAL / REPORTS -> TRIAL BALANCE | DAY TOTAL (clears batch & prints summary)`
  * `/menu/diagnostics`: `OPERATOR FUNCTION -> DIAGNOSTICS -> CDU (Dispense Test / Sensor Voltage) | SPR (Printer) | MCR (Card) | MODEM/TCP`
  * `/menu/device_reset`: `OPERATOR FUNCTION -> DIAGNOSTICS -> CDU -> RESET / INITIALIZE (or press CLEAR at root menu)`
  * `/menu/keys_sec`: `OPERATOR FUNCTION -> HOST SETUP -> KEY MANAGEMENT -> MASTER KEY ENTRY | SYSTEM SETUP -> PASSWORD`

### GRGBanking

* **Models:** `H22N`, `H68N/H68V` (Cash Recyclers), `P2800`, `E300` (AP: GRG FeelView / XFS Supervisor)
* **Entry:**
  * Open upper/rear service door -> Flip physical `MAINTENANCE / SUPERVISOR` switch (or press `SUPERVISOR` button on rear I/O board) (Operator screen transitions automatically from FeelView Customer UI to GRG Maintenance/Supervisor GUI)
* **Exit:** Maintenance GUI -> Click `[EXIT / RETURN TO SERVICE]` -> Flip physical `MAINTENANCE` switch back to `NORMAL`
* **Defaults:** Supervisor/Admin: `000000` or `123456` | Operator: `111111` (FI builds enforce smartcard/token + custom PIN)
* **Menus:**
  * `/menu/cash_replen`: `SUPERVISOR -> CASH MANAGEMENT -> [REPLENISH / CASSETTE LOAD] -> Input Denomination/Count per Cassette -> [VERIFY] -> [CONFIRM]`
  * `/menu/settlement`: `SUPERVISOR -> ACCOUNTING / TOTALS -> [PRINT COUNTERS] -> [SETTLE / CLEAR COUNTERS]`
  * `/menu/diagnostics`: `SUPERVISOR -> HARDWARE DIAGNOSTICS -> [CDM / CRM (Dispenser/Recycler)] -> [SELF TEST / PATH CHECK] | [CARD] | [PRINTER] | [EPP]`
  * `/menu/device_reset`: `SUPERVISOR -> HARDWARE DIAGNOSTICS -> Select Module -> [INITIALIZE / RESET]`
  * `/menu/keys_sec`: `SUPERVISOR -> SECURITY / KEY MGMT -> [EPP KEY LOAD] (Manual XOR Components or RKL) | [USER MANAGEMENT]`

---

## EFTPOS (`/field_ops/eftpos`)

### Quest Payment Systems

#### Countertop & Mobile (`/eftpos/quest/countertop_mobile`)

* **Models:** `QT720`, `QT850`, `MT330`, `Airpay TAP` / Android-based units
* **Entry:**
  * **Standard Keypad (`QT720`/`MT330`):** Press `FUNC + ENTER` simultaneously (or `FUNC -> function code + ENTER`)
  * **Touch (`QT850` / `Airpay`):** Tap top-right gear/menu icon OR 5 rapid taps on Quest logo / top-left corner
* **Exit:** Press `CANCEL` repeatedly until idle screen (`"INSERT / TAP CARD"` or `"READY FOR POS"`) returns
* **Defaults:** Merchant / Supervisor Passcode: `1111` or `0000` (Acquirer-provisioned on bank fleets: CBA/NAB/ANZ/Westpac) | Technician / Debug Menu: `9999` or dynamic daily/serial-derived code (via Quest Fleet / TMS)
* **Menus:**
  * `/menu/debug_funcs` (`Press FUNC + ENTER -> Enter Function Code`):
    * `00` or `01` -> Terminal Info (Serial, PPID, Software/EMV Kernel Build, Acquirer ID)
    * `05 / 10` -> Comms / Host Ping & TMS (Terminal Management System) Parameter Download
    * `11 / 12` -> Logon / RSA / DUKPT Key Init (acquirer host handshake)
    * `20 / 21` -> SAF (Store-and-Forward) Queue View / Force Upload
    * `70 / 99` -> Diagnostics / Hardware Test (Magstripe, ICC Chip, Contactless RF, Display, Printer, Comms Trace)
  * `/menu/settlement`: `FUNC -> [SETTLEMENT] (or Func 02 / 03) -> [PRE-SETTLEMENT] (trial) | [SETTLEMENT] (closes batch & prints Z-total)`
  * `/menu/diagnostics`: `Menu -> [DIAGNOSTICS / TECH] -> [COMMS TEST] (TCP/IP / 4G / Serial ECR link) | [READER TEST] | [PRINT CONFIG]`
  * `/menu/device_reset`: **Warm Reboot:** Hold `CLEAR + FUNC` (or `CLEAR + . / -`) for 3 sec | **Hard Cycle:** Disconnect base/battery 10 sec
  * `/menu/keys_sec`: `Menu -> [SECURITY / KEY MGMT] -> [INJECT / INIT KEYS] (KMS / RKL) | [CLEAR SAF / RESET POS LINK]`

#### UT430 Unattended (`/eftpos/quest/ut430`)

* **Hardware:** Quest `UT430` Unattended Terminal (`128x32` Graphic LCD, `IP45`, `RS232 / USB / MDB / Ethernet+3G`)
* **Entry:**
  * **Keypad Menu Trigger:** Press `0` (center bottom key) or hold `YELLOW < + GREEN O` for 3 sec
  * **Alt / Host-Gated Builds:** Press `RED X + YELLOW <` simultaneously, or trigger via VMC/Kiosk controller service menu
  * **Wake-up Trigger:** Press any key or insert dummy/cleaning card to wake from low-power sleep
* **Exit:** Press `RED X` (Cancel) repeatedly until display returns to `"Welcome"` / `"INSERT OR TAP YOUR CARD"`
* **Defaults:** Merchant / Operator Passcode: `1111` or `0000` | Technician / Commissioning PIN: `9999` or TMS daily code
* **Menus:**
  * `/menu/navigation`: `▲ / ▼` (bottom-left/right white keys): Scroll | `GREEN O`: Enter | `YELLOW <`: Clear/Back | `RED X`: Cancel
  * `/menu/settlement`: `Menu -> [TOTALS / SETTLEMENT] -> [PRE-SETTLEMENT] (trial X-total) | [SETTLEMENT] (closes batch & flushes to host)`
  * `/menu/diagnostics`: `Menu -> [DIAGNOSTICS / INFO] -> [VERSION / ABOUT] (Serial, PPID, Build) | [COMMS TEST] (3G/4G/Eth) | [READER TEST]`
  * `/menu/device_reset`: **Warm Reboot:** Hold `YELLOW <` (Clear) + `RED X` (Cancel) for 3–5 sec | **Hard Cycle:** Unplug 5V–34V DC 6-pin Molex/MDB 10 sec
  * `/menu/keys_sec`: `Menu -> [HOST LOGON / KEY INIT] (RSA/DUKPT refresh) | [TMS DOWNLOAD] (pull config from Quest Cloud EFTPOS)`

### Ingenico

* **Models:** `Move/3500`, `Move/5000`, `Desk/3500`, `Desk/5000`, `Lane/3000/5000/7000` (Telium Tetra / AXIUM Android)
* **Entry:**
  * **Telium Keypad:** Press `F` key (or `. / #` key on Lane series) -> `[ADMIN / SUPERVISOR]`
  * **Lane Series Shortcut:** Press `2 + 6 + 3 + 4 -> ENTER -> F` (opens Telium Manager / LLT menu)
  * **AXIUM Android (`DX8000`):** Swipe down notification shade -> `Settings` OR 5 rapid taps on corner -> Admin PIN
* **Exit:** Press red `CANCEL` button repeatedly until application idle screen reloads
* **Defaults:** Telium Manager / Supervisor: `1234` or `0000` (or `123456` on bank-managed Linkly/ANZ/Westpac builds)
* **Menus:**
  * `/menu/settlement`: `F -> [BATCH / SETTLEMENT] -> [SETTLE] (or [TOTALS] for non-zeroing X-report)`
  * `/menu/diagnostics`: `F -> [CONTROL PANEL] -> [TERMINAL SETTINGS] -> [HARDWARE / DIAGNOSTICS] (Comms, Contactless, Modem/Wi-Fi, Print Sys Info)`
  * `/menu/device_reset`: **Warm Reboot:** Hold yellow `CLEAR + .` (punctuation key) simultaneously for 3 seconds
  * `/menu/keys_sec`: `Telium Manager (2634 -> ENTER -> F) -> [INITIALIZATION] -> [PARAMETERS / TMS CALL] / [KEY INJECTION]`

### Verifone

* **Models:** `VX520`, `VX680`, `V200c`, `V240m`, `P400`, `M400`, `T650p` (Verix V / VOS / VOS2 / Android)
* **Entry:**
  * **Verix / Engage Keypad:** Press `F2 + F4` simultaneously (or `1 + 5 + 9` simultaneously, or `F1 + F3`)
  * **P400 / M400 Pinpad:** Press `1 + 5 + 9` simultaneously (or `0 + #` on boot) -> System Mode
* **Exit:** System Mode -> Select `[EXIT]` or `[RESTART APP]` (or press red `CANCEL` to return to payment idle)
* **Defaults:** System Mode Password: `1 + ALPHA + ALPHA + 6 + 6 + 8 + 3 + 1` (legacy Verix `166831`) OR `9416557` (Engage VOS2) | Merchant / Supervisor PIN: `1234` or `0000`
* **Menus:**
  * `/menu/settlement`: `Merchant Menu -> [SETTLEMENT] -> [SETTLE BATCH] (or [REPORTS] -> [TOTALS])`
  * `/menu/diagnostics`: `System Mode -> [DIAGNOSTICS] -> [SYS INFO] | [COMMS / PING] | [MSR / SMARTCARD / CTLS TEST] | [KEYPAD / DISPLAY]`
  * `/menu/device_reset`: `System Mode -> [RESTART]` (or hold green `ENTER + 7` on boot to force OS/download recovery)
  * `/menu/keys_sec`: `System Mode -> [SECURITY] -> [KEY MGMT / ADE / DUKPT] (verifies loaded key slots; tamper trips require factory reload)`

### PAX

* **Models:** `A920`, `A920Pro`, `A80`, `A35`, `S300`, `D210` (PAXSTORE / PayDroid Android & Prolin)
* **Entry:**
  * **Prolin (`S300`/`D210`):** Press `FUNC + 1` (or hold `FUNC` on boot) -> System Menu
  * **PayDroid (`A920`/`A35`):** Swipe down top bar -> `[Settings]` (or tap `[PAXSTORE]` / 5x corner tap in payment app) -> Admin Password
* **Exit:** Exit Settings / System Menu -> Tap payment app icon (or reboot terminal)
* **Defaults:** Prolin / PayDroid System Password: `9876` or `pax9876@@` (newer PayDroid builds: `000000` or merchant-set PIN)
* **Menus:**
  * `/menu/settlement`: `Payment App -> [MENU / ≡] -> [SETTLEMENT / BATCH CLOSE] -> Enter Merchant PIN`
  * `/menu/diagnostics`: `Android Settings -> [About Phone] / [PAX Diagnostics] -> [Card Reader Test] / [Network] / [Battery & Tamper Status]`
  * `/menu/device_reset`: Hold physical `POWER` button (right side) 3 sec -> `[Restart]` (or pull battery on `A920` if frozen)
  * `/menu/keys_sec`: `PayDroid -> [Key Injection / PED Manager] -> Check LMK / DUKPT key slots (RKI via PAXSTORE)`

### Tyro & Linkly

* **Models:** ANZ/AU Integrated Middleware & Terminals (`Tyro CounterTop/Mobile`, `Linkly / PC-EFTPOS Client`)
* **Entry:**
  * **Tyro Terminal:** Press `MENU` key -> `[CONFIGURATION]` or `[DIAGNOSTICS]` (or hold `CLEAR + ENTER` to reboot)
  * **Linkly / PC-EFTPOS (POS PC):** Click Windows System Tray `[Linkly Client]` icon -> `[Ctrl + Panel]` -> `[Logon]` / `[Settlement]` / `[Pinpad Status]`
* **Exit:** **Tyro:** Press `STOP / CANCEL` repeatedly to return to `"Tap or Insert Card"` | **Linkly:** Minimize tray utility
* **Defaults:** Tyro Admin PIN: Merchant-configured 4-digit PIN (or Tyro Helpdesk daily dynamic token for deep system unlock)
* **Menus:**
  * `/menu/settlement`: **Tyro:** `MENU -> [SETTLEMENT] -> [SETTLE NOW]` | **Linkly:** `Tray Icon -> [Settlement] -> [Pre-Settlement / Settle]`
  * `/menu/diagnostics`: **Tyro:** `MENU -> [NETWORK & DIAGNOSTICS] -> [CONNECTION TEST] / [TERMINAL INFO] (TID / MID / Firmware)` | **Linkly:** `Tray Icon -> [Diagnostics] -> [Comms Check] / [Pinpad Loopback Test] / [View Logs]`
  * `/menu/device_reset`: **Tyro:** Hold `CLEAR + ENTER` (or `STOP + CLEAR`) for 3 sec | **Linkly:** Restart `Linkly Client` Windows service

---

## Kiosks & Vending (`/field_ops/kiosk`)

### Android Kiosks

#### Native Pinning (`/kiosk/android/native_pinning`)

* **Scope:** Android OS Screen Pinning (`AOSP / Samsung OneUI`)
* **Entry:**
  * **Gesture Nav:** Swipe up from bottom & hold
  * **3-Button Nav:** Touch & hold `Back + Overview/Recents` simultaneously
  * **2-Button Nav:** Touch & hold `Back + Home` simultaneously
* **Exit:** Re-engage pin icon in Overview/Recents (or lock screen)
* **Defaults:** Unlocks to lockscreen PIN/Pattern if `"Ask for PIN before unpinning"` is active

#### Fully Kiosk (`/kiosk/android/fully_kiosk`)

* **Scope:** Fully Kiosk Browser / Single App Kiosk (Industry standard retail/signage)
* **Entry:**
  * **Default:** Swipe in from left edge (hold briefly on Android 10+ gesture nav)
  * **Tap Gestures:** 5 rapid taps anywhere (foreground) OR 7 rapid taps anywhere (any app)
  * **Corner Sequence:** 2x rapid taps Top-Left + 2x rapid taps Bottom-Right (within 3 sec)
* **Exit:** Left Drawer -> `[EXIT KIOSK MODE]` or `[GOTO ANDROID SETTINGS]`
* **Defaults:** Kiosk PIN: User-defined (blank = immediate prompt bypass) | Remote Admin: `http://<ip>:2323`
* **Menus:**
  * `/menu/diagnostics`: `Left Drawer -> [SETTINGS] -> [DEVICE MANAGEMENT] / [WEB CONTENT] -> Reload / Clear Cache`
  * `/menu/device_reset`: `Left Drawer -> [RESTART APP] or [REBOOT DEVICE] (requires root/Device Owner)`

#### MDM Lockdown (`/kiosk/android/mdm_lockdown`)

* **Scope:** Managed Home Screen (Intune), Samsung Knox Manage, Scalefusion, Hexnode
* **Entry:**
  * **Intune MHS:** Tap `[Exit Kiosk Mode]` in top-right overflow menu (or 5–7 taps on logo/version string)
  * **Samsung Knox:** `Volume Up + Volume Down` x3, or tap hidden admin key icon -> Enter Exit Code
  * **Scalefusion / Hexnode:** 5 to 7 rapid taps in Top-Left corner (or center screen) -> Admin Passcode
* **Exit:** Re-launch Managed Home Screen / Knox Kiosk launcher from app drawer (or reboot)
* **Defaults:** No static default; requires MDM tenant Exit PIN or offline console bypass token
* **Menus:**
  * `/menu/diagnostics`: `Admin Overlay -> [Wi-Fi Settings] / [Device Info] / [Sync MDM Policy]`

#### Elo Commercial (`/kiosk/android/elo_commercial`)

* **Scope:** EloView / Elo I-Series Commercial Android Displays
* **Entry:** Simultaneous press & hold of physical `HOME + POWER` buttons (or 5 rapid taps in blank header whitespace)
* **Exit:** Tap `[Exit to EloView]` or reboot unit
* **Defaults:** Control Panel Password: `1elo` (factory default) | Kiosk PIN: `1234`
* **Menus:**
  * `/menu/diagnostics`: `Control Panel -> [Home] -> [Android Home] / [Network] / [Display Calibration]`

### Windows Kiosks

#### Assigned Access (`/kiosk/windows/assigned_access`)

* **Scope:** Windows 10/11 UWP / Edge Single-App Kiosk (Above Lock Screen)
* **Entry:**
  * **Hardware Keyboard:** `Ctrl + Alt + Del` -> Sign out / Switch to Local Admin account
  * **Legacy Win 8.1/10 Touch:** Hold `Shift` + press `Windows Key` 5 times (or hold hardware `Win` + press `Power`)
* **Exit:** Sign out of Admin account -> Log back into Kiosk user profile (auto-launches kiosk shell)
* **Defaults:** Kiosk account has auto-login (no password); requires separate local/domain Admin credentials
* **Menus:**
  * `/menu/diagnostics`: `Admin Session -> [Settings] -> [Accounts] -> [Assigned Access] / Event Viewer / Device Manager`

#### Shell Launcher (`/kiosk/windows/shell_launcher`)

* **Scope:** Custom Win32 Shell Replacement (`explorer.exe` replaced by POS/Kiosk EXE)
* **Entry:**
  * **Hardware Keyboard:** `Ctrl + Shift + Esc` (Task Manager) -> `File -> Run new task -> explorer.exe` or `cmd.exe`
  * **Accessibility Escape:** `Win + U` (opens Ease of Access / Settings) -> Break out via file dialog
  * **Boot Interruption:** Hard power-off twice during Windows boot -> 3rd boot triggers `WinRE` -> Safe Mode w/ Command Prompt
* **Exit:** Kill `explorer.exe` via Task Manager -> Run `<kiosk_app>.exe` (or reboot)
* **Menus:**
  * `/menu/device_reset`: `Task Manager -> End Task on frozen POS/Kiosk binary -> File -> Run new task -> Restart binary`

#### SiteKiosk & KioWare (`/kiosk/windows/sitekiosk_kioware`)

* **Scope:** Commercial Windows Kiosk Shells (`SiteKiosk / KioWare`)
* **Entry:**
  * **KioWare:** 4-corner tap sequence (`Top-Left -> Top-Right -> Bottom-Right -> Bottom-Left`) OR `Ctrl + Alt + Shift + F12`
  * **SiteKiosk:** Press `Esc` 5 times rapidly (or hold Top-Left corner 5 sec) -> Enter Config Password
* **Exit:** Exit Configuration Tool -> Select `[Start Kiosk Mode]`
* **Defaults:** SiteKiosk: blank or `admin` | KioWare: `admin / kioware` (site-configured at install)
* **Menus:**
  * `/menu/diagnostics`: `Config Tool -> [Hardware / Peripherals] (Bill Acceptor, Printer, Touch, Watchdog logs)`

### Vending Systems

#### Crane Media (`/kiosk/vending/crane_media`)

* **Scope:** Crane Merchandising Systems (`Media / Media2 Touchscreen`: BevMax, Merchant, National)
* **Entry:**
  * **Physical:** Open main cabinet door -> Press internal yellow/red `SERVICE` button on VMC board
  * **Touchscreen (Quick/Operator):** 5 rapid taps in Top-Left corner (above product grid) -> Enter Service PIN
* **Exit:** Service UI -> Tap `[EXIT SERVICE MODE]` -> Close & latch cabinet door
* **Defaults:** Service PIN: `0000` or `1234` (Level 1 Operator vs. Level 2 Technician)
* **Menus:**
  * `/menu/cash_replen`: `Service Menu -> [COIN / BILL] -> [TUBE FILL] / [DISPENSE COINS] (tracks MDB tube inventory)`
  * `/menu/settlement`: `Service Menu -> [ACCOUNTING / DEX] -> [VIEW SALES] / [CLEAR RESETTABLE] / [TRIGGER DEX READ]`
  * `/menu/diagnostics`: `Service Menu -> [DIAGNOSTICS] -> [TEST VEND / MOTORS] | [DROP SENSOR] | [REFRIGERATION TEMP] | [MDB BUS]`
  * `/menu/device_reset`: `Service Menu -> [SYSTEM] -> [CLEAR ERRORS] / [HOME MOTORS] / [REBOOT UI]`

#### Nayax Touch (`/kiosk/vending/nayax_touch`)

* **Scope:** Nayax `VPOS Touch / Onyx` (Cashless Touch Terminals on Vending/Kiosks)
* **Entry:**
  * **Screen Touch:** Tap the `[3-Line Hamburger Menu]` icon (or 5 rapid taps on Nayax logo / top-left corner) -> `[Technician Mode]`
  * **Remote:** Nayax Core Web Portal / MoMa App -> `[Machines]` -> `[Remote Restart / Technician]`
* **Exit:** Technician Menu -> Scroll down -> Select `[EXIT]` or `[RESTART]` (returns to `"Tap/Scan to Pay"`)
* **Defaults:** Technician Password: `123123` (or `8888 / 0000` on older firmware revisions)
* **Menus:**
  * `/menu/diagnostics`: `Technician Mode -> [CONNECTIVITY / RSSI] (Cellular/SIM signal) | [MDB STATUS] | [DEX TEST]`
  * `/menu/device_reset`: `Technician Mode -> [RESTART] (soft reboot) OR [FACTORY RESET] (re-pulls parameters from Nayax Core)`

#### Cantaloupe Engage (`/kiosk/vending/cantaloupe_engage`)

* **Scope:** Cantaloupe (USA Technologies) `ePort Engage / G11` Touch Readers
* **Entry:**
  * **Screen Touch:** Tap Top-Left corner 3 times -> Tap Bottom-Right corner 3 times (or hold screen center 5 sec during idle)
* **Exit:** Technician Screen -> Tap `[EXIT / SAVE]` (returns to idle attract screen)
* **Defaults:** Technician PIN: `0000` or last 4 digits of device Serial Number (site-configured in Seed Live)
* **Menus:**
  * `/menu/diagnostics`: `Tech Menu -> [NETWORK TEST] (4G LTE/Signal) | [VMC / MDB POLL] | [CARD READER TEST]`
  * `/menu/device_reset`: `Tech Menu -> [REBOOT TERMINAL] / [FORCE CONFIG SYNC]`

#### Legacy VMC Keypad (`/kiosk/vending/legacy_vmc_keypad`)

* **Scope:** SandenVendo / Royal Vendors / AMS / USI (`GVC1/GVC2` Controllers)
* **Entry:**
  * Open outer door -> Press internal `SERVICE MODE` button on main logic board cover
  * Some AMS/USI units: Press `* + #` on customer keypad with door open
* **Exit:** Press internal `SERVICE MODE` button again (or press `*` repeatedly to back out to Sales Mode)
* **Defaults:** Physical door lock + internal button gated (optional 4-digit passcode: `0000` or `4321`)
* **Menus:**
  * `/menu/diagnostics`: `Service Mode -> Keypad 1–9 navigation (# = Save/Enter, * = Back/Exit) -> [MOTOR TEST] / [TEMP] / [ERROR LOGS]`
  * `/menu/device_reset`: `Service Mode -> [ERRORS] -> Hold # for 3 seconds to clear stored VMC fault codes`

---

## Master Entry & Reset Quick-Reference Matrix

| Domain | Brand / Platform | Primary Entry Trigger | Warm Reboot / Hardware Fallback | Default Credential / Auth |
| :--- | :--- | :--- | :--- | :--- |
| ATM | Hyosung | `ENTER -> CLEAR -> CANCEL -> 1 -> 2 -> 3` | Rear `IN SUPERVISOR` switch / `CLEAR` at OP Main | Master: `555555` \| Op: `111111` |
| ATM | Genmega | `CLEAR -> ENTER -> CLEAR -> 1 -> 2 -> 3` | Touch: 3x corner tap / `CLEAR` at root | Master: `555555` \| Op: `111111` |
| ATM | Triton | `CLEAR + ENTER` (simultaneous) | Bezel corner tap (ARGO) / RL5000 rear switch | Admin: `123456` / `000000` |
| ATM | NCR | Physical `SUPERVISOR` toggle switch | Fascia / rear cabinet interlock switch | `1234` / `0000` (SysApp) |
| ATM | Diebold Nixdorf | `SOP` button or `KEYSWITCH` turn | Agilis service toggle switch | `1234` / `000000` + hardware key |
| ATM | Puloon / Esprit | `ENTER -> CLEAR -> CANCEL -> 1 -> 2 -> 3` | Rear chassis `SERVICE` push-button | Master: `555555` / `000000` |
| ATM | Hantle | `CLEAR -> ENTER -> CLEAR -> 1 -> 2 -> 3` | Hold `CLEAR + ENTER` (2 sec) | Master: `555555` / `000000` |
| ATM | GRGBanking | Physical `MAINTENANCE` toggle switch | Rear I/O `SUPERVISOR` push-button | `000000` / `123456` |
| EFTPOS | Quest (`QT/MT/Airpay`) | `FUNC + ENTER` (5x logo tap on touch) | Hold `CLEAR + FUNC` (3 sec) | `1111` / `0000` \| Tech: `9999` |
| EFTPOS | Quest `UT430` | `0` key or hold `YELLOW < + GREEN O` (3 sec) | Hold `YELLOW < + RED X` (3–5 sec) | `1111` / `0000` \| Tech: `9999` |
| EFTPOS | Ingenico (Telium) | `F` key (`2 + 6 + 3 + 4 -> ENTER -> F`) | Hold `CLEAR + .` (3 sec) | `1234` / `0000` / `123456` |
| EFTPOS | Verifone (Engage/Verix) | `F2 + F4` or `1 + 5 + 9` simultaneously | System Mode -> `RESTART` | `166831` (Verix) / `9416557` (VOS2) |
| EFTPOS | PAX (`A920 / S300`) | `FUNC + 1` (Prolin) / Top swipe Settings | Hold side `POWER` button (3 sec) | `9876` / `pax9876@@` |
| EFTPOS | Tyro / Linkly | Tyro: `MENU` key \| Linkly: System Tray icon | Tyro: Hold `CLEAR + ENTER` (3 sec) | Merchant PIN / Linkly service |
| Kiosk | Android (Pinning) | Swipe up & hold (Gesture) / `Back + Recents` | External USB `Win + B` / `Esc` | Device Lockscreen PIN |
| Kiosk | Fully Kiosk (Android) | Left edge swipe / 5x or 7x rapid taps | 2x Top-Left + 2x Bottom-Right (3 sec) | Custom Kiosk PIN / `:2323` |
| Kiosk | Intune / Knox MDM | 5x–7x rapid taps on logo/corner | MDM Console `"Exit Kiosk"` / Offline Code | Tenant MDM Exit PIN |
| Kiosk | Elo Android (EloView) | 5x rapid taps in header whitespace | Hold physical `HOME + POWER` buttons | Control Panel: `1elo` / `1234` |
| Kiosk | Windows Assigned Access | `Ctrl + Alt + Del` -> Switch User | Hold `Shift` + tap `Win` 5x (touch) | Local/Domain Admin Account |
| Kiosk | Windows Custom Shell | `Ctrl + Shift + Esc` -> Run `explorer.exe` | `Win + U` or 2x hard boot -> `WinRE` | Local Windows Admin |
| Kiosk | SiteKiosk / KioWare | 4-corner clockwise tap / Hold Top-Left 5 sec | `Esc` x5 rapid / `Ctrl+Alt+Shift+F12` | `admin` / `kioware` |
| Vending | Crane Media | 5x rapid taps Top-Left corner | Internal VMC yellow/red `SERVICE` button | `0000` / `1234` |
| Vending | Nayax VPOS Touch | Tap `≡` menu icon (5x Top-Left) -> Tech Mode | MoMa App / Nayax Core remote restart | `123123` |
| Vending | Cantaloupe Engage | 3x Top-Left + 3x Bottom-Right taps | Hold screen center 5 sec on idle | `0000` / last 4 of Serial |
| Vending | Legacy VMC Keypad | Internal `SERVICE MODE` button (`* + #`) | Hold `#` (3 sec) in Errors menu | Door lock + `0000` / `4321` |
