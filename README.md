# CheatBreaker Launcher — downloads

Baixe o launcher: [CheatBreaker-Launcher.zip](https://github.com/2O99/cheatbreaker-updates/raw/main/CheatBreaker-Launcher.zip) (tem o `CheatBreaker Launcher.exe` e o LEIA-ME).

O launcher lê `latest.json` deste repositório toda vez que abre. Se o `CheatBreaker-Launcher.exe` daqui for diferente do dele, ele baixa este, se troca e abre de novo sozinho.

Para publicar uma versão nova: troque `CheatBreaker-Launcher.exe` e `CheatBreaker-Launcher.zip` e gere o `latest.json` com
`cb-pack manifest --launcher CheatBreaker-Launcher.exe --base https://raw.githubusercontent.com/2O99/cheatbreaker-updates/main --version <versão> --out latest.json`.
