<div dir="rtl">

مواردی که به ترتیب در مورد آنها صحبت خواهیم کرد:

- آپدیت اولیه و تغییر رمزعبور
- نصب nginx
- نصب ntp و تنظیم timezone سیستم
- نوشتن config برای nginx
- نصب و تنظیمات لازم برای فایروال IPTABLES
- SSH hardening

<hr>

### 1. آپدیت اولیه

در ابتدای امر که سرور رو تحویل گرفتیم و پسورد سرور را (هم یوزر روت و هم یوزر ubuntu) عوض کردیم، بهتره که یک upgarde انجام بشه تا نرم افزارهایی که روی سیستم نصب شدند، به جدیدترین (و پایدارترین) نسخه خودشون آپگرید بشن.
برای انجام اینکار، بعد از گرفتن مشخصات سرور و ssh زدن به اون، دستورات زیر رو بزنید:

تغییر پسورد با دستور زیر انجام میشود:

</div>

`passwd`

<div dir="rtl">

که پسورد یوزر شما را عوض میکند.
پسورد یوزر روت هم باید تغییر کند:

</div>

```bash
sudo su -
passwd
```

<div dir="rtl">

انجام آپگرید:

</div>

```bash
sudo su - # change user to root
apt update
apt upgrade -y
reboot
```
<div dir="rtl">

علت اینکه در آخرکار `reboot` کردیم، این است که در هنگام آپگرید، کرنل هم آپدیت میشود. برای تغییر کرنل سیستم و اعمال فیچرهای جدید آن، باید سیستم دوباره راه اندازی شود.

<hr>

### 2. نصب Nginx
نسخه نرم افزار nginx که در ریپوزیتوری رسمی دیستروی ubuntu قرار دارد، `1.14` است که برای کار ما مفید نیست. لذا باید ابتدا ریپوزیتوری رسمی nginx را به `apt` اضافه کنیم تا بتوانیم نسخه جدیدتری را بگیریم. 

با توجه به [گفته خود سایت](https://www.nginx.com/resources/wiki/start/topics/tutorials/install/) سازنده، ریپوزیتوری را اینگونه اضافه میکنیم:
</div>


```bash
sudo echo "deb https://nginx.org/packages/ubuntu/ $(cat /etc/os-release  | grep UBUNTU_CODENAME | cut -d '=' -f2) nginx" > /etc/apt/sources.list.d/nginx.list

apt-key adv --keyserver keyserver.ubuntu.com --recv-keys ABF5BD827BD9BF62

apt update
apt install nginx

systemctl start nginx
systemctl enable nginx
```

<div dir="rtl">
</div>