# 🐧 My Linux Setup (Pardus)

Bu dosya, Pardus (Debian tabanlı) üzerinde sıfırdan kurduğum yazılım geliştirme ortamını belgelemek için oluşturulmuştur. Hem kendim için hatırlatma, hem de başka geliştiriciler için rehber olması amacıyla hazırlanmıştır.

---

## 📦 Sistem Bilgileri

* **Dağıtım:** Pardus 23 (Debian Bookworm tabanlı)
* **Masaüstü Ortamı:** GNOME / XFCE (kullandığın ortam hangisiyse burayı değiştirebilirsin)
* **Amaç:** Backend geliştirme, Discord botları, Node.js & Python projeleri

---

## 🔧 Kurduğum Temel Araçlar

Aşağıdaki paketler sistem kurulumundan sonra ilk yüklediklerim:

* `git`
* `curl`
* `build-essential`
* `python3`
* `python3-pip`
* `docker.io`
* `code` veya `codium` (VS Code / VSCodium)

Kurulum komutu:

```bash
sudo apt update && sudo apt install git curl build-essential python3 python3-pip docker.io -y
```

---

## 📘 VS Code Eklentileri

Kurulum sonrası yüklediğim eklentiler:

* ESLint
* Prettier
* GitLens
* Python Extension
* Docker

---

## 🟢 Node.js Kurulumu (NVM ile)

Node.js’in güncel kalması için NVM kullanıyorum.

**NVM Kurulumu:**

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
source ~/.bashrc
```

**Node (LTS) Kurulumu:**

```bash
nvm install --lts
```

---

## 🍃 MongoDB (Docker Üzerinden)

Pardus üzerinde resmi MongoDB paketi bulunmadığı için Docker kullanıyorum.

**MongoDB 7.0 çalıştırma:**

```bash
sudo docker run -d --name mongodb -p 27017:27017 mongo:7.0
```

**Durum kontrolü:**

```bash
sudo docker ps
```

**Mongo shell’e giriş:**

```bash
sudo docker exec -it mongodb mongosh
```

---

## 🔗 Proje Geliştirme İçin Bağlantı Adresi

Docker üzerindeki MongoDB için bağlantı dizesi:

```
mongodb://localhost:27017
```

---

## 📝 Terminal Kısayolları (Alias)

Zamanla eklemeyi planladığım alias örnekleri:

```bash
alias gs="git status"
alias gl="git log --oneline --graph --decorate --all"
alias mk="sudo systemctl restart mongod"
```

---

## 🎯 Hedefler

* Linux üzerinde tam profesyonel backend geliştirme ortamı kurmak
* Node.js + Express + MongoDB projeleri geliştirmek
* Discord botları için modern ve hızlı altyapı oluşturmak

---

**Bu dosya düzenli olarak güncellenecektir.**
