Instrukcja stawiania srodowiska developerskiego.

Środowisko developersie oparte jest o dokera wiec pierwszy krok to - Zainstaluj dockera (google Twoim przyjacielem)

Każdy z serwisów posiada własne repo.
Obecnie dostępne serwisy:
 - wellen - główna aplikacja istruct
 - wellen-search - serwis wyszukiwarki 



Repozytorim wellen-docker musi znajdować sie w tym samym katalogu co pozostałe repozytoria serwisów. np:
```shell
/root/dev-env/wellen-docker
/root/dev-env/wellen
/root/dev-env/wellen-search
```

Instrukcja zakłada ze powyższe serwisy zostały juz wychekoutowane

Po wychekoutowaniu repo wellen-docker nalezy pobrac zanonimizowany backup bazy danych mysql do katalogu bazy danych dockera i rozpakowac
```shell
cd wellen-docker/mysql/
mkdir -p dump/mysql
cd dump/mysql 
scp -i klucz root@136.243.40.231:/mnt/backups/anon/ready_anon_db/anon.tgz .
tar zxvf anon.tgz  
```

TEMP
Obecnie nalezy zmienic w .env dane dostepowe do bazy na pomigracji wszystkich użytkowników na nowy model dokera zmienimy to uprawnienia i wrzucimy do .env.docker
```shell
APPLICATION_DATABASE=anon
DATABASE_USER=anon
DATABASE_PASSWORD=anon
```

Edytujemy plik hosts
```shell
sudo vim /etc/hosts
```
dopisujemy linię
```shell
127.0.0.1 www.wetesty.local wetesty.local
```

Wchodzimy do repo wellen np /root/dev-env/wellen i kopiujemy .env
```shell
cp .env.docker .env
```
Wchodzimy do repo wellen-docker i uruchamiamy dockera
```shell
docker-compose up

```

Po zakonczeniu tej operacji opuszczamy shell kontenera (wpisz exit)
Wchodzimy do kontenera z php
```shell
docker exec -it -uwww-data wetesty_php bash
```
Zakladamy brakujace katalogi
```shell
cd /home/www/istruct/current
mkdir -m 777 ./data/logs
mkdir -m 777 ./data/cache
```
Uruchamiamy composer
```shell
composer install
```
Nastepnie bower
```shell
bower install
```
```shell
bin/istruct-migrations migrate
```
```shell
bin/istruct-assets build
```
Uwaga, ponizszy moze na razie nie zadzialac
```shell
bin/istruct system-translate:phrases:dump-json
```
Gdyby powyższe polecenie nie zadziałało edytujemy `/etc/passwd` i dla użytkownika `www-data` dodajemy powłokę `/bin/bash`
 tak aby otrzymać ```www-data:x:1000:33:www-data:/var/www:/bin/bash```

Gdy otrzymamy błąd `file_put_contents(/home/www/istruct/current/public/js/translate/pl/js-translate.js): failed to open stream: Permission denied` to wykonujemy `chown -R www-data:www-data public/*`

Potem
```shell
chmod 777 ./vendor/ezyang/htmlpurifier/library/HTMLPurifier/DefinitionCache/Serializer
```

Teraz mamy juz wszystko gotowe

### Redis
Do przeglądania kluczy w redisie możemy użyć aplikacji RedisInsight dla której w konfiguracji połączenia podajemy `127.0.0.1:6379` i `127.0.0.1:6380`

### N8N
Wywoływanie poleceń
```shell
docker exec -it wetesty_n8n n8n --help
# docker exec -it wetesty_n8n n8n user-management:reset
```

### hosty
- https://wetesty.local - aplikacja
- http://wetesty.local:1080 - mailcatcher

### Tip & tricks
* Gdy `docker` ma problem z postawieniem sieci i krzyczy

`[+] Running 1/0
✘ Network wellen-docker_wetesty_net  Error                                                                        0.0s
failed to create network wellen-docker_wetesty_net: Error response from daemon: invalid pool request:
Pool overlaps with other one on this address space
`

należy pozbyć się starych sieci wywołując `docker network prune` i ponownie `docker-compose up`
lub gdy chcemy usunąć pojedyncze sieci to `docker network ls` i `docker network rm ID`

* Gdy w `wellen-search` uruchomienie polecenia z konsoli powoduje permission denied należy wykonać `chmod +x bin/console`