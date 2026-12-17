# Privacy Policy

**Effective Date:** December 17, 2026  
**Application:** SECONDLAND  
**Developer:** KKH STUDIO  
**Repository:** https://github.com/HimelKhan006/secondland-pricacy-policy

SECONDLAND, developed by KKH STUDIO, is an open-source, privacy-first Android Work Profile manager and app cloner. All functionality runs **100% locally on your device**.

---

## 1. Zero Data Collection

SECONDLAND **does not collect, store, track, or transmit** any personal information, device identifiers, or usage analytics.

* **No Backend Servers:** The app does not communicate with any remote servers.
* **No Ads or Trackers:** Zero third-party analytics, crash-reporting SDKs, or advertising libraries are included.
* **Open-Source Verifiable:** This repository serves as the public privacy documentation for SECONDLAND, ensuring full transparency.

---

## 2. Permissions & Local Usage

To create and manage an Android Work Profile and clone user-selected apps, SECONDLAND uses the following Android system permissions strictly on your device:

| Permission | Local Purpose | Data Leaves Device? |
| :--- | :--- | :---: |
| `BIND_DEVICE_ADMIN` | Provision, isolate, freeze/hide, and manage your Work Profile as Profile Owner. | **No** |
| `QUERY_ALL_PACKAGES` | List apps installed on your device so you can choose which ones to clone, launch, or manage. | **No** |
| `REQUEST_INSTALL_PACKAGES` | Pass and install user-selected APKs from Personal Profile to Work Profile via Android's `PackageInstaller`. | **No** |

All configuration settings and isolation preferences are stored strictly inside your device's local private storage.

---

## 3. Third-Party Sharing

Because no user data is collected or transmitted, **nothing is ever shared with third parties**.

---

## 4. Data Retention & Deletion

You remain in complete control of your device data:
* **Remove Work Profile:** Go to **Settings > Passwords & accounts > Work > Remove work profile** to delete the isolated profile and all data inside it.
* **Uninstall App:** Uninstalling SECONDLAND permanently removes all local app preferences.

---

## 5. Changes to This Policy

Any future updates to this Privacy Policy will be committed directly to this repository by KKH STUDIO with an updated effective date.

---

## 6. Contact

If you have any questions or privacy concerns regarding SECONDLAND, please open an issue on GitHub or contact KKH STUDIO directly:

* **GitHub Issues:** https://github.com/HimelKhan006/secondland-pricacy-policy/issues
* **Email:** kkhchimel@gmail.com