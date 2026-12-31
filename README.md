# Fosco Client — downloads

Baixe o launcher: [CheatBreaker-Launcher.zip](https://github.com/2O99/cheatbreaker-updates/raw/main/CheatBreaker-Launcher.zip) (tem o `Fosco Client.exe` e o `cheatbreaker.pak`, que é o jogo; deixe os dois na mesma pasta).

O launcher lê `latest.json` deste repositório toda vez que abre. Se o `CheatBreaker-Launcher.exe` daqui for diferente do dele, ele baixa este, se troca e abre de novo sozinho. O jogo (`cheatbreaker.pak`) também é baixado quando muda.

Para publicar uma versão nova: troque `CheatBreaker-Launcher.exe`, `cheatbreaker.pak` e `CheatBreaker-Launcher.zip` e gere o `latest.json` com
`cb-pack manifest --launcher CheatBreaker-Launcher.exe --pak cheatbreaker.pak --base https://raw.githubusercontent.com/2O99/cheatbreaker-updates/main --version <versão> --out latest.json`.
