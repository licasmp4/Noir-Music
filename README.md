<p align="center">
  <img src="docs/heroi.svg" width="100%" alt="Noir Music. Seus amigos ouvem a mesma música, ao vivo. Nasceu aqui; hoje é o Ouvir junto, dentro do Noir.">
</p>

<p align="center">
  <a href="https://github.com/licasmp4/Noir-downloads"><b>Baixar o Noir</b></a> &nbsp;·&nbsp; <a href="#como-funciona">Como funciona</a> &nbsp;·&nbsp; <a href="#para-quem-mexe-no-código">Código</a>
</p>

> [!IMPORTANT]
> **O Noir Music virou o Ouvir junto, dentro do [Noir](https://github.com/licasmp4/Noir-downloads).** É lá que ele continua crescendo. Este repositório guarda o app original, de 18 de novembro de 2026, e não recebe mais novidades.


<p align="center">
  <img src="docs/ouvir-junto.jpg" width="100%" alt="O Ouvir junto dentro do Noir, com a capa grande, a letra sincronizada e a fila.">
</p>
<p align="center"><sub>O Ouvir junto, hoje, dentro do Noir. Capa, música e artista do print foram inventados.</sub></p>

<br>

<h2 align="center">O que mudou de lá para cá</h2>

| | Noir Music, o original | Ouvir junto, no Noir |
|:---|:---:|:---:|
| **Ouvir e controlar** | Mac e Windows | Mac, Windows e Linux |
| **Tocar para a sala** | só no Mac | Mac, Windows e Linux |
| **Ouvir no celular** | não | Android |
| **Letra traduzida** | não | sim |
| **Perfil, amigos e conquistas** | não | sim |
| **Tela e câmera na mesma turma** | não | sim |
| **Atualiza com um clique** | não | sim |

<br>

<h2 align="center">Como funciona</h2>
<p align="center">Quem toca usa o próprio app de música. O Noir Music leva o som para a sala, e todo mundo controla.</p>

| | |
|:---|:---|
| **Som** | Opus estéreo, 48 kHz a 256 kbps. Cada pacote leva uma cópia do anterior: se um se perde, o próximo traz de volta. |
| **Só a música** | No Mac, captura apenas o app de música. Avisos, Discord e o resto do computador ficam de fora. |
| **Volume justo** | O volume de quem toca é compensado: o Spotify a 50% não deixa os amigos ouvindo baixo. |
| **Conexão** | Um código `NM-XXXX-XXXX` e o som vai direto entre os computadores. Se a internet não deixar, passa por um retransmissor. |
| **Letra** | Sincronizada, do LRCLIB. |
| **Equalizador** | Dez faixas. |
| **Visual** | A capa em alta no centro e o player de vidro, que entorta a própria capa. |

<br>

<h2 align="center">Para quem mexe no código</h2>

```
app/src/
  room.rs      a sala: fila, pedidos dos amigos e quem toca
  audio.rs     Opus de música, cópia do pacote anterior e saída com folga
  capture.rs   o som só do app de música (ScreenCaptureKit)
  player.rs    lê e controla o Spotify e o Apple Music
  search.rs    busca do Spotify e capas do iTunes
  lyrics.rs    letra sincronizada
  eq.rs        equalizador
  app.rs       as telas; glass_gl.rs é o vidro, o mesmo do Noir
net/           a rede do Noir, com a mensagem "musica" repassada pela sala
```

O caminho da mudança para dentro do Noir está em [INTEGRAR_NOIR.md](INTEGRAR_NOIR.md).

<details>
<summary><b>Usar o app original</b></summary>

<br>

- **Windows, só para ouvir:** baixe o [NoirMusic-Windows.zip](https://github.com/licasmp4/Noir-Music/releases/download/windows/NoirMusic-Windows.zip), extraia e abra o `NoirMusic.exe`.
- **Mac:** compile com `./mac/build-app.sh` (precisa de `brew install opus`). Na primeira vez, o Mac pede permissão de **Gravação de Tela e Áudio do Sistema** e de **Automação**.

| Busca | Como |
|:---|:---|
| **Spotify** | O catálogo inteiro. Quem toca cria um app grátis em [developer.spotify.com](https://developer.spotify.com/dashboard) e cola o Client ID e o Secret nos ajustes. |
| **Apple Music** | A biblioteca de quem toca. O catálogo inteiro exige a conta de desenvolvedor da Apple. |

</details>

<details>
<summary><b>Testar sem clicar</b></summary>

<br>

`NM_DEMO=1` abre com dados de mentira. Também há `NM_AUTO=host`, `NM_AUTO=join:CODIGO`, `NM_VOLUME=0` e `NM_SHOT=tela.png`.

O registro fica em `~/Library/Application Support/Noir Music/log.txt` (Mac) ou `%APPDATA%\Noir Music\log.txt` (Windows).

</details>

> [!WARNING]
> Retransmitir o som do Spotify ou do Apple Music vai contra os termos de uso deles. Use com o seu grupo de amigos, por sua conta.

<br>

<p align="center">Criado por <a href="https://github.com/licasmp4"><b>licas.mp3</b></a></p>
