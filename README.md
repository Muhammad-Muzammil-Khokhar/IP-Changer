<div align="center">

  <h1>🕵️‍♂️ Auto IP Changer (Tor Changer)</h1>
  
  <h3>Powered by CYBER SQUAD FORGE | Stay Anonymous PK 🇵🇰</h3>

  <p>
    <a href="https://github.com/Muhammad-Muzammil-Khokhar">
      <img src="https://img.shields.io/badge/MAINTAINED%20BY-Muhammad%20M.%20MUZAMMIL%20KHOKHAR-red?style=for-the-badge&logo=github" alt="Maintained by">
    </a>
    <img src="https://img.shields.io/badge/LANGUAGE-BASH%20SCRIPT-green?style=for-the-badge&logo=gnu-bash" alt="Bash Script">
    <img src="https://img.shields.io/badge/NETWORK-TOR%20ANONYMITY-blueviolet?style=for-the-badge&logo=tor-browser" alt="Tor Anonymity">
    <img src="https://img.shields.io/badge/LICENSE-MIT-yellow?style=for-the-badge" alt="License">
  </p>

  <br>

</div>

---

## 📝 Description

**Auto IP Changer** is an advanced privacy automation tool designed for **Cybersecurity Researchers, Penetration Testers, and Privacy Enthusiasts**.
It automates the process of routing traffic through the **Tor Network**, ensuring dynamic identity protection by rotating your Public IP address at user-defined intervals.

> *"Hide in the noise. Become the ghost."* - **Cyber Squad Forge**

### ⚡ Key Features
- 🔄 **Auto Rotation:** Changes IP address automatically every X seconds.
- 🌍 **Tor Circuit:** Forces fresh Tor exit nodes for every request.
- 🛡️ **Privacy Shield:** Prevents IP leaks during security assessments.
- 🚀 **Smart Detection:** Auto-detects root privileges and required dependencies.

---

## ⚠️ Legal Disclaimer

> **Please Note:** This tool is designed for **Educational Purposes** and **Ethical Security Testing** only.
> The developer (**Engr. Muhammad Muzammil Khokhar**) and **Cyber Squad Forge** are not responsible for any misuse of this tool.
> Ensure you adhere to all local laws and regulations while using anonymity tools.

---

## 💻 Supported Platforms
| OS | Status | Remarks |
| :--- | :---: | :--- |
| **Kali Linux** 🐉 | ✅ | Recommended |
| **Parrot OS** 🦜 | ✅ | Tested |
| **Ubuntu / Debian** 🐧 | ✅ | Working |
| **Termux** 📱 | ⚠️ | Root Required |

---

## ⚙️ Prerequisites

Before running the tool, ensure you have `tor` installed. The script usually handles dependencies, but you can manually install them:

```shell
sudo apt-get update
sudo apt-get install tor -y
```
---

## Installation

You can either `git clone` the repository or `curl` the Bash script.

Using Git (Recommended) :

```shell
git clone https://github.com/Muhammad-Muzammil-Khokhar/IP-Changer.git
ls
cd IP-Changer
```

Using `curl`:

```shell
curl -O https://raw.githubusercontent.com/Muhammad-Muzammil-Khokhar/IP-Changer/main/IP-Changer.sh
chmod +x IP-Changer.sh
```

## Usage

Run the script with root privileges:

```shell
sudo bash IP-Changer.sh
```

The script allows you to choose:

How long to stay connected to one Tor exit node (in seconds),

And how many times you want to change your IP (or unlimited times if you choose 0).
