# GameLoop Conference 2027

Il sito di [GameLoop Conference](https://conf.gameloop.it), la conferenza online e gratuita sullo sviluppo di videogiochi organizzata dalla community [GameLoop](https://gameloop.it).

È realizzato con [Hugo](https://gohugo.io) e il tema [Blowfish](https://blowfish.page).

## Compilare il sito

Serve [Hugo](https://gohugo.io/installation/) 0.168.0 o successivo (il sito è stato provato con la 0.171.0, anche senza la versione extended). Il tema è un sottomodulo Git, quindi va scaricato insieme al repository:

```sh
git clone --recurse-submodules https://github.com/GameLoop-it/GameLoopConf.git
cd GameLoopConf
hugo server        # anteprima in locale
hugo --minify      # sito da pubblicare, in public/
```

## Contribuire

Correzioni e suggerimenti sono benvenuti tramite issue o pull request.

Per proporre un talk usa invece il [modulo per i contributi](https://docs.google.com/forms/d/1zzJewf1iUNRuUIdznlU3A1MdXwOCYxZmx2N9nKQxU6k/viewform), oppure scrivici su [Discord](https://discord.com/invite/VzVMpFq).

## Licenza

Copyright © 2026 GameLoop.it

- **Codice** (template in `layouts/`, CSS e configurazione): licenza [MIT](LICENSE). Alcuni template sono adattati dal tema [Blowfish](https://github.com/nunocoracao/blowfish), anch'esso sotto licenza MIT, © Nuno Coração.
- **Testi e immagini** (`content/` e immagini in `assets/`): licenza [Creative Commons BY-NC-SA 4.0](LICENSE-CONTENT). L'immagine di sfondo e i loghi sono stati generati con ChatGPT.
- **Nome e loghi** di GameLoop e GameLoop Conference (compresa l'icona in `static/`) non sono coperti da queste licenze. Le condizioni d'uso sono nella pagina [Press kit](https://conf.gameloop.it/presskit/).

Il tema in `themes/blowfish/` mantiene la propria licenza.
