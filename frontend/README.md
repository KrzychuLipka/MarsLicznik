# Frontend

## Budowanie plików statycznych (HTML, JS...)

Poniższe komendy wymagają zainstalowania [Node.js](https://nodejs.org) (działa z wersją 24).

Należy utworzyć plik `.env.local`, do którego trzeba zapisać zawartość `.env` (i ewentualnie ją edytować).

Następnie zainstalować zależności i zbudować wersję produkcyjną:

```bash
$ npm install
$ npm run build
```

Powstałe pliki znajdują się w katalogu `dist/`.
