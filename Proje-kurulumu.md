## Kurulum öncesi gereklilikler
> Projeyi çalıştırmak için bilgisayarınızda bu teknolojiler yüklü olmalı.
1. git: https://gist.github.com/derhuerst/1b15ff4652a867391f03
2. docker: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04
3. docker-compose: https://www.digitalocean.com/community/tutorials/how-to-install-docker-compose-on-ubuntu-16-04
4. nodejs: https://nodejs.org/en/download/package-manager/

## Kurulum
1. Projeyi githubdan çek. 
> `git clone https://github.com/mgurdal/CyberPanel.git`
2. Front-end için gerekli modülleri yükle.
> `cd CyberPanel/frontend`

> `yarn install` veya `npm install`
3. İlk buildi oluştur.
> `yarn build` veya `npm build`
4. docker imajlarını oluştur.
> `docker-compose build`
5. Projeyi çalıştır.
> `docker-compose up -d`
6. Arayüzden kontrel et.
> http://0.0.0.0:9000 adresinde proje açılmalı
