# Python Projects

Projetos pequenos que fiz aprendendo Python, um por pasta: jogos no terminal, apps com interface gráfica em Tkinter, jogos com Turtle, automações com APIs e web scraping. Também tem um pacote com mais de 380 exercícios de Python.

| Pomodoro | Gerenciador de senhas | Frases do Kanye |
|---|---|---|
| ![Pomodoro](docs/images/pomodoro.png) | ![Gerenciador de senhas](docs/images/password-manager.png) | <img src="docs/images/kanye.png" alt="Frases do Kanye" width="220" /> |

![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/Tkinter-interface-0B5FFF?style=flat-square)
![Turtle](https://img.shields.io/badge/Turtle-jogos-2ea44f?style=flat-square)

## Projetos

| # | Projeto | O que faz | Tipo |
|---|---|---|---|
| 01 | [Hangman](Project01%20-%20Hangman) | Jogo da forca no terminal, com arte ASCII | Terminal |
| 02 | [Caesar cipher](Project02%20-%20Caesar-cipher) | Codifica e decodifica mensagens com a cifra de César | Terminal |
| 03 | [Blind Auction](Project03%20-%20Blind-Auction) | Leilão às cegas: cada um dá um lance e o maior vence | Terminal |
| 04 | [Blackjack](Project04%20-%20Blackjack) | Vinte e um contra o computador | Terminal |
| 05 | [Coffee Machine](Project05%20-%20Coffee%20Machine) | Máquina de café com estoque de ingredientes e troco | Terminal |
| 06 | [Turtle Graphics](Project06%20-%20Turtle%20Graphics) | Desenhos com a biblioteca Turtle | Turtle |
| 07 | [Turtle race](Project07%20-%20Turtle%20race) | Corrida de tartarugas: você aposta numa cor antes da largada | Turtle |
| 08 | [Sketch](Project08%20-%20Scketch) | Desenhar na tela com as setas do teclado | Turtle |
| 09 | [Snake Game](Project09%20-%20Snake%20Game) | Jogo da cobrinha com placar, em módulos (`snake`, `food`, `scoreboard`) | Turtle |
| 10 | [US States](Project10%20-%20Us-States) | Quiz para acertar os 50 estados no mapa dos EUA | Turtle + pandas |
| 11 | [Phonetic alphabet](Project11%20-%20Phonetic_alphabet) | Converte uma palavra para o alfabeto fonético da OTAN | pandas |
| 12 | [Miles to Km](Project12%20-%20Miles_to_Killometers) | Conversor de milhas para quilômetros | Tkinter |
| 13 | [Pomodoro](Project13%20-%20pomodoro) | Timer Pomodoro com pausas curtas e longas | Tkinter |
| 14 | [Password manager](Project14%20password-manager) | Gera senhas e salva site, usuário e senha | Tkinter |
| 15 | [Birthday wisher](Project15-birthday-wisher) | Manda e-mail de parabéns no dia do aniversário, a partir de um CSV | SMTP |
| 16 | [ISS overhead](Project16%20-issoverhead) | Avisa por e-mail quando a Estação Espacial passa por cima e já é noite | API + SMTP |
| 17 | [Quizzler](Project17-quizzlerapp) | Quiz de verdadeiro ou falso com perguntas da Open Trivia DB | Tkinter + API |
| 18 | [Rain alert](Project18-rain_alert) | Manda SMS se vai chover hoje (OpenWeatherMap + Twilio) | API |
| 19 | [Stock news](Project19-stock_news) | Avisa por SMS quando uma ação varia muito, com as notícias do dia | API |
| 20 | [100 movies](Project20-100movies) | Raspa a lista dos 100 filmes para assistir e salva em `movies.txt` | Web scraping |
| 21 | [Kanye quotes](Project21-kanye_quotes) | Mostra uma frase aleatória do Kanye a cada clique | Tkinter + API |
| 22 | [Amazon price tracker](Project22-Automated%20Amazon%20Price%20Tracker) | Lê o preço de um produto na Amazon e manda e-mail quando cai | Web scraping + SMTP |

Mais um, no menor tamanho:

<img src="docs/images/milhas-km.png" alt="Conversor de milhas para km" width="230" />

## Exercícios

A pasta [380+ Exercises - Python Programming Mega Pack - Built-in](380%2B%20Exercises%20-%20Python%20Programming%20Mega%20Pack%20-%20Built-in) tem os exercícios do pacote, organizados por assunto: `print()`, cálculos, strings, listas, dicionários, funções e o resto do básico.

## Como rodar

Cada projeto roda sozinho:

```bash
cd "Project13 - pomodoro"
python main.py
```

Os projetos que mandam e-mail ou SMS (15, 16, 18, 19 e 22) precisam das suas próprias credenciais. No código elas aparecem como `YOUR_...` ou são lidas de variáveis de ambiente (`OWM_API_KEY`, `AUTH_TOKEN`).
