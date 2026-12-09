# PICONS

Пиконы (логотипы) каналов для IPTV-плееров, которые умеют брать их по URL.

## Ссылки для IPTV-плеера

Для EPG epgx:

```
https://raw.githubusercontent.com/alexirgas/picons/main/PICONS/PICONS%20EPGX/
```

Для EPG light:

```
https://raw.githubusercontent.com/alexirgas/picons/main/PICONS/PICONS%20LIGHT/
```

Эти адреса указывают на папки. Плеер сам добавляет к ним название канала (tvg-name) и расширение `.png`, поэтому в настройках плеера вписывается только адрес папки, заканчивающийся на `/`.

Пример ссылки на отдельный файл:

```
https://raw.githubusercontent.com/alexirgas/picons/main/PICONS/PICONS%20EPGX/Домашний.png
```

Если открыть адрес папки в браузере, будет «404: Not Found». Это нормально: GitHub не показывает список файлов по raw-ссылке. Проверять нужно ссылку на конкретный файл.

## Что где лежит

- `PICONS/PICONS EPGX` — названия файлов совпадают с названиями каналов в EPG epgx.
- `PICONS/PICONS LIGHT` — те же пиконы, переименованные под каналы EPG light. Если канала в light нет, имя файла осталось исходным.
- `PICONS/index-epgx.csv`, `index-light.csv`, `index-extra-from-light.csv` — таблицы соответствия файлов каналам и причины, по которым часть пиконов не скачалась.