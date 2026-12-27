# A5 · Cadena de custodia · Autoescuela Faro

**Quién recoge:** Adrian Marquez · **Dónde:** la máquina web (198.18.80.10 / 10.80.1.10)
· **Cómo:** Se copia cada fichero con `cp -p` (conserva fecha y permisos, sin tocar el original) y se saca la huella con `sha256sum`, verificada después con `sha256sum -c`.


| Evidencia | De dónde sale | Hora de la copia (UTC) | SHA-256 | Quién la tiene |
| access.log | /var/log/nginx/access.log | 2026-12-27 10:15:19 | 7844f8edd760ee5deaeeed358f1fd80ec6067cb4d2e53e466a030dcc22cfbcd7 | 🖊 tu nombre |
| auth.log | /var/log/auth.log | 2026-12-27 10:15:19 | 925e641afa98b548813756b83074baa46c6c0953c0c4b16e2befc78a2f9affa8 | 🖊 tu nombre |
| crontab-profesor.txt | crontab -l -u profesor | 2026-12-27 10:15:19 | ca5c95b8633958750f7ad9ee08bc5eefc6bb29fe9c8874d6d84896f4ffc038f9 | 🖊 tu nombre |
| foto-dni.php (webshell) | /var/www/faro/subidas/foto-dni.php | 2026-12-27 10:15:19 | 7f132cd3059416d61807d2cf4dfdda86ef73d092213eb0f3a3dcb3d1fce9868b | 🖊 tu nombre |

Comprobación:  `sha256sum -c hashes.sha256` → `copias/access.log: OK`, `copias/auth.log: OK`, `copias/crontab-profesor.txt: OK`, `copias/foto-dni.php: OK`
