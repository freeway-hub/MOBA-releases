# MOBA — builds de teste

Só as builds do jogo, sem código-fonte. O jogo se atualiza sozinho ao abrir.

## Instalar (só na primeira vez)

1. Baixe o ZIP: **[MOBA-releases-main.zip](https://github.com/freeway-hub/MOBA-releases/archive/refs/heads/main.zip)**
2. Extraia para uma pasta sua (por exemplo `Documentos\MOBA`).
3. Abra `game\moba.exe`. Se o Windows avisar ("O Windows protegeu o computador"), clique em **Mais informações → Executar assim mesmo**.

Depois disso é só abrir o `moba.exe`. Quando sair uma build nova, ele baixa só o que mudou e reabre sozinho.

## Servidor

O jogo entra sozinho no servidor online. Se ninguém jogou nos últimos 15 minutos, o servidor está dormindo: a primeira
conexão pode levar até 1 minuto.

## Pastas

- `game/` — o jogo para Windows.
- `server/` — o servidor (Linux), que roda no Render.
- `latest.txt` — número da build mais nova.
