## Önsöz
Bu makalede, Debian üzerinde MARIADB, PHP_FPM, NGINX, OCI8 ve PDO_OCI kurulumu anlatılmaktadır. Makalede verilen kuruluma ait komutlar kurulacak yazılımların ve işletim sisteminin sürümüne göre değişiklik gösterebilir. Kurulumda adı geçen modüller ihtiyaca göre kurulabilir veya atlanabilir. Örneğin Oracle veri tabanına bağlantı ihtiyacınız yok ise OCI8 ve PDO_OCI kurulmayabilinir.

## Kurulumu Yapılacak Paketlerin Sürüm Numaraları (Versiyon)
* Debian (10.4)
* MariaDB (10.5)
* Php-Fpm (7.4.8)
* Nginx (1.19.1 Mainline)
* OCI8 (19.8)
* PDO_OCI (1.0)

## DEBİAN Kurulumu
Debian kurulumu burada detaylı anlatılmayacaktır. Ancak Debian kurulumunda aşağıdaki hususlara dikkat edilmelidir.
* LVM özelliği ile diski yapılandırın. LVM, modüler disk kümeleri oluşturulmasını, böylelikle de istenildiğinde mevcut disk alanı üzerinde istenilen boyutlandırmanın yeniden yapabilmesini sağlar. Disk alanının yetersiz kaldığı durumlarda LVM ile oluşturulan disk veri kümesine kolaylıkla yeni disk veya disk bölümleri ilave edebilir, ihtiyaca göre disk alanı şekillendirilebilir.
* Debian, sunucu bilgisayar olarak kullanılacaksa performansı artırmak için KDE ve GNOME gibi masaüstü ortamlarını kurmayın.
* Kurulum dilini İngilizce seçin. Konum Türkiye ve Klavye Düzeni Türkçe seçilebilir.
* "Yazılım Seçimi" ekranında hiçbir paketi seçmeyin. Gereksiz paket kurmak sunucuyu yoracaktır veya açıklık getirebilir. İhtiyaç duydukça paketleri kurun.

## İhtiyaç Duyulan Bazı Debian Paketlerinin Kurulumu
Aşağıdaki paketlere ihtiyaç duyulması sebebiyle kurulmalıdır.<br>

**ssh:** Güvenli uzak bağlantı için kurun<br>
**unzip:** Sıkıştırılmış dosyaları açar<br>
**curl:** Client URL veri transferi için<br>
**gupg2:** OpenPGP şifreleme standardı<br>
**ca-certificates:** CA sertifikalarının PEM dosyalarını yükler<br>
**lsb-release:** İşletim sisteminin versiyonunu verir<br>
**apt-transport-https:** Şifreli apt install işlemini yapar<br>

>`# apt-get install ssh net-tools unzip curl wget gnupg2 ca-certificates lsb-release apt-transport-https`

Debian işletim sistemine `ssh` erişimlerinde `root` kullanıcısı ile login olabilmek için `PermitRootLogin` parametresi `yes` olarak değiştirilmelidir.<br>!Dikkat: `root` kullanıcısına izin verilmesi güvenlik açığı yaratabilir. Eğer `root` ile erişim izni verilmeyecekse anlatılan tüm komutlar `sudo` komutu ile çalıştırılabilir.
>`# vi /etc/ssh/sshd_config`<br>
`PermitRootLogin yes`<br><br>
`# /etc/init.d/ssh restart`

## VMWARE TOOLS Kurulumu
VMware üzerine kurulan sanal işletim sistemlerinin VMware katmanları ile daha istikrarlı (stabil) çalışabilmesi için VMware tarafından sağlanan bir takım sürücülere (drivers) ihtiyaç duyulur. VMware Tools, ihtiyaç duyulan sürücüleri işletim sistemine kuran yazılımdır. Aynı zamanda uzak ekran bağlantısını daha kaliteli ve kullanışlı duruma getirir. Öncelikle VMware Center panelinden aşağıda görülen “Install VMware Tools” linkine basarak sürücülerin olduğu sanal cd-rom’u sanal sunucuya bağlayın. Daha sonrasında aşağıdaki komutları takip edin. Düzgün kurulum sağlandığında aşağıdaki ekran görüntüsü kaybolacaktır.
 
>`# mkdir /mnt/cdrom`<br>
`# mount –t iso9660 /dev/cdrom /mnt/cdrom`<br>
`# cd /mnt/cdrom`<br>
`# cp VMwareTools-10.1.7-5541682.tar.gz /tmp`<br>
`# cd /tmp`<br>
`# tar zxf VMwareTools-10.1.7-5541682.tar.gz`<br>
`# cd vmware-tools-distrib`<br>
`# perl vmware-install.pl`<br>
`# reboot`<br>

## MARIADB Kurulumu
MariaDB’nin son sürümünü kurmak için MariaDB depolarından birini kullanacağız. Debian ve MariaDB sürüm numaralarına göre depolara erişim komutlarının parametrelerinde değişiklik olacaktır. Bu nedenle yeni kurulum yapmadan önce <https://downloads.mariadb.org/mariadb/repositories>  adresinden Debian ve MariaDB sürüm numaralarına göre oluşturulacak komutlar kopyalanarak çalıştırılması daha uygun olacaktır. Burada çalışan konfig `Debian 10.4 (Buster)` `MariaDb 10.5` sürümleri için geçerlidir.

>`# apt-get install software-properties-common dirmngr`<br>
`# apt-key adv --fetch-keys 'https://mariadb.org/mariadb_release_signing_key.asc'`<br>
`# add-apt-repository 'deb [arch=amd64] http://kozyatagi.mirror.guzel.net.tr/mariadb/repo/10.5/debian buster main'`<br>
`# apt-get update`<br>
`# apt-get install mariadb-server`<br>
`# /etc/init.d/mariadb start`<br>

## PHP-FPM Kurulumu
PHP’nin son sürümünü kurmak için değil PHP deposunu kullanacağız. Bu doküman hazırlandığında PHP’nin son sürümü 7.4’dür. PHP’nin ilave kütüphaneleri ihtiyaca göre eklenebilir veya çıkarılabilir. Örneğin programlarınızda e-posta servisi kullanılmayacaksa imap kütüphanesi kurulmayabilir.
>`# apt-key adv --fetch-keys 'https://packages.sury.org/php/apt.gpg'`<br>
`# echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | tee /etc/apt/sources.list.d/php7.list`<br>
`# apt-get install php7.4-fpm php7.4-bz2 php7.4-curl php7.4-gd php7.4-imap php7.4-json php7.4-mbstring php7.4-mysql php7.4-odbc php7.4-opcache php7.4-pgsql php7.4-snmp php7.4-soap php7.4-xml php7.4-zip`<br>
`# /etc/init.d/php7.4-fpm start`<br>

## ORACLE OCI8 Kurulumu
Php ile Oracle Veritabanına bağlanabilmek için aşağıdaki işlemler ve komutlar sırası ile çalıştırılmalıdır.
https://www.oracle.com/database/technologies/instant-client/linux-x86-64-downloads.html adresinden aşağıdaki komutlarla `oracle client` `base` ve `sdk` paketlerinin son sürümleri indirilir. Bu doküman yazıldığında 19.8.0.0.0 sürümü bulunmaktadır.

Oracle Instant Client paketlerinin konumlanacağı dizin oluşturuluyor.
>`# mkdir /opt/oracle`<br>
`# cd /opt/oracle`<br>

Oracle sitesinden Instant Client paketleri indiriliyor.
>`# wget https://download.oracle.com/otn_software/linux/instantclient/19800/instantclient-basic-linux.x64-19.8.0.0.0dbru.zip`<br>
`# wget https://download.oracle.com/otn_software/linux/instantclient/19800/instantclient-sdk-linux.x64-19.8.0.0.0dbru.zip`<br>

Oracle Instant Client için sıkıştırılmış zip dosyaları açılıyor.<br>
>`# unzip instantclient-basic-linux.x64-19.8.0.0.0dbru.zip`<br>
`# unzip instantclient-sdk-linux.x64-19.8.0.0.0dbru.zip`<br>

Oluşan dizinde sürüm numaralarından kurtulmak için sembolink oluşturuluyor.
>`# ln -s instantclient_19_8 instantclient`<br>

İhtiyacımız kalmayan zip dosyaları siliniyor.
>`# rm *.zip`<br>

Web Sunucusu ve Php Fpm kullanıcıları için kütüphanelere erişim izni veriliyor.
>`# find instantclient_19_8 -type f -exec chmod 644 {} +`<br>
`# find instantclient_19_8 -type d -exec chmod 755 {} +`<br>

PHP OCI8 modülünün derlenebilmesi için php-dev paketi kuruluyor.
>`# apt-get install php7.4-dev`<br>

OCI8 kaynak kodları indiriliyor.
>`# wget https://pecl.php.net/get/oci8-2.2.0.tgz`<br>

Kaynak kodları derleniyor ve kurulumu yapılıyor.
>`# phpize7.4`<br>
`# ./configure --with-oci8=instantclient,/opt/oracle/instantclient --with-php-config=/usr/bin/php-config7.4`<br>
`# make`<br>

oci8.so dosyası /usr/lib/php/20190902/ dizinine otomatik oluşturuluyor. Okuma izinleri ayarlanıyor.
>`# make install`<br>
`# chmod 644 /usr/lib/php/20190902/oci8.so`<br>

PHP’nin görmesi için konfigure ediliyor.
>`# echo '; priority=10' > /etc/php/7.4/mods-available/oci8.ini`<br>
`# echo 'extension=oci8.so' >> /etc/php/7.4/mods-available/oci8.ini`<br>
`# chmod 644 /etc/php/7.4/mods-available/oci8.ini`<br>
`# phpenmod oci8`<br>

Çalışma yolu güncelleniyor.
>`# sh -c "echo /opt/oracle/instantclient > /etc/ld.so.conf.d/oracle-instantclient.conf"`<br>
`# ldconfig`<br>

PHP’nin OCI8’i görmesi için restart ediliyor.
>`# /etc/init.d/php-fpm restart`<br>

OCI8, PHP tarafından görülüp görülmediği test ediliyor. Eğer listede var ise işlem tamamdır.
>`# php –m`

## PDO_OCI Kurulumu
PDO farklı veri tabanlarına aynı komut setleri ile bağlanmayı ve işlem yapılmasını sağlayan bir erişim kontrol sürücüsüdür. PHP kurulumu sırasında `pdo_mysql`, `pdo_pssql` ve `pdo_odbc` otomatik kurulur. Ancak oracle bağlantı sürücüsü olan `pdo_oci` elle kurulmalıdır. PDO_OCI kaynak kodları https://github.com/php/php-src/tree/PHP-7.4.8 adresinden indirilir. Kaynak kodları indirilirken PHP sürüm numarasına (versiyon) dikkat edilmelidir. Bu dokümanın yazıldığı sırada kurduğumuz PHP sürümü 7.4.8’dir.

PDO_OCI için PHP sürüm numarası öğreniliyor.
>`# php –v`<br>
   `PHP 7.4.8 (cli) (built: Jul 13 2020 16:37:51) ( NTS )`<br>
   `Copyright (c) The PHP Group`<br>
   `Zend Engine v3.4.0, Copyright (c) Zend Technologies`<br>
       `with Zend OPcache v7.4.8, Copyright (c), by Zend Technologies`<br>

PHP sürüm numarasına göre PDO_OCI kaynak dosyaları (source) indiriliyor ve zip dosya açılıyor.
>`# cd /tmp`<br>
`# wget https://github.com/php/php-src/archive/PHP-7.4.8.zip`<br>
`# unzip https://github.com/php/php-src/archive/PHP-7.4.8.zip`<br>

PDO_OCI kaynak dosyalarının olduğu dizine geçilerek derleme ve kurulum yapılıyor.
>`# cd php-src-PHP-7.4.8/ext/pdo_oci`<br>
`# phpize7.4`<br>
`# ./configure --with-pdo-oci=instantclient,/opt/oracle/instantclient,19.8`<br>
`# make`<br>

pdo_oci.so /usr/lib/php/20190902/ dizinine otomatik oluşturuluyor. Okuma izinleri ayarlanıyor.
>`# make install`<br>
`# chmod 644 /usr/lib/php/20190902/oci8.so`<br>

PHP’nin görmesi için konfigure ediliyor.
>`# echo '; priority=20' > /etc/php/7.4/mods-available/pdo_oci.ini`<br>
`# echo 'extension=pdo_oci.so' >> /etc/php/7.4/mods-available/pdo_oci.ini`<br>
`# chmod 644 /etc/php/7.4/mods-available/pdo_oci.ini`<br>
`# phpenmod pdo_oci`<br>

PHP’nin PDO_OCI’yi görmesi için restart ediliyor.
>`# /etc/init.d/php-fpm restart`<br>

PDO_OCI, PHP tarafından görülüp görülmediği test ediliyor. Eğer listede var ise işlem tamamdır.
>`# php –m`<br>

## NGINX WEB SERVER Kurulumu
Nginx’in son sürümlerini kurmak için Nginx deposunu kullanacağız. Bu doküman hazırlandığında Nginx’in Mainline serisi son sürümü 1.19.1’dir.
>`# apt-key adv --fetch-keys 'https://nginx.org/keys/nginx_signing.key'`<br>
`# apt-key fingerprint ABF5BD827BD9BF62`<br>
`# echo "deb http://nginx.org/packages/mainline/debian $(lsb_release -sc) nginx" | tee /etc/apt/sources.list.d/nginx.list`<br>
`# apt-get update`<br>
`# apt-get install nginx`<br>
`# /etc/init.d/nginx start`<br>