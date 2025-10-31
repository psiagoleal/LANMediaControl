# 🎵 Remote Media Control (Python + Flask)

Controle a reprodução de mídia do seu Windows via navegador (iOS/Android/PC) com uma interface web simples.

![Interface Demo](https://via.placeholder.com/800x500.png?text=Remote+Media+Control+Interface)

## ✨ Funcionalidades

- Controles: Play/Pause, Próxima Faixa, Faixa Anterior
- Controle de volume do sistema (Windows)
- Informações básicas da faixa (mock)
- Interface responsiva em [templates/player.html](/mnt/c/Git/LANMediaControl/templates/player.html)

## 📦 Pré-requisitos

- Python 3.12
- Windows 10/11
- Mesmo Wi‑Fi para acessar via rede local

## 🛠 Stack

- Web: Flask
- Mídia/Teclas: keyboard
- Volume (Windows): pycaw + comtypes
- HTTP: requests

Arquivos principais:
- Entrada: [main.py](/mnt/c/Git/LANMediaControl/main.py) → chama [`server.run`](/mnt/c/Git/LANMediaControl/server.py)
- App Flask: [server.py](/mnt/c/Git/LANMediaControl/server.py)
- Página: [templates/player.html](/mnt/c/Git/LANMediaControl/templates/player.html)
- Config do projeto: [pyproject.toml](/mnt/c/Git/LANMediaControl/pyproject.toml)

## 🚀 Setup com uv (recomendado)

1) Instale o uv (https://docs.astral.sh/uv/getting-started/)

2) Adicione as dependências ao projeto:
```sh
uv add flask requests keyboard pycaw comtypes
```

3) (Opcional) Defina variáveis de ambiente:
- API_KEY: token do Genius (se desejar buscar letras)
- SERVER_IP: IP de bind (padrão: 0.0.0.0)
- PORT: porta (padrão: 5000)
- FLASK_DEBUG: 1/0 para habilitar/disable debug (padrão: 1)

Exemplos:
- PowerShell:
```powershell
$env:API_KEY="seu_token"
$env:SERVER_IP="0.0.0.0"
$env:PORT="5000"
$env:FLASK_DEBUG="1"
```
- CMD:
```bat
set API_KEY=seu_token
set SERVER_IP=0.0.0.0
set PORT=5000
set FLASK_DEBUG=1
```
- Bash:
```bash
export API_KEY=seu_token
export SERVER_IP=0.0.0.0
export PORT=5000
export FLASK_DEBUG=1
```

Observação: Um arquivo `.env` não é carregado automaticamente pelo código atual. Para usá-lo, instale `python-dotenv` e carregue-o no início de [server.py](/mnt/c/Git/LANMediaControl/server.py).

## ▶ Execução

- Com uv:
```sh
uv run python main.py
```

- Python puro:
```sh
python main.py
```

Acesse no navegador:
- Local: http://localhost:5000
- Rede: http://SEU_IP:5000

## 🔌 Endpoints

- GET `/` → Renderiza [templates/player.html](/mnt/c/Git/LANMediaControl/templates/player.html)
- GET `/track-info` → JSON com info da faixa mock
- POST `/control` → body: `{"action":"playpause"|"next"|"previous"}`
- POST `/volume` → body: `{"level": 0..100}`

Implementação no app:
- Entrada: [`main.main`](/mnt/c/Git/LANMediaControl/main.py)
- Servidor: [`server.app`](/mnt/c/Git/LANMediaControl/server.py), [`server.run`](/mnt/c/Git/LANMediaControl/server.py)

## 📝 Notas

- Em alguns sistemas, para enviar teclas de mídia com `keyboard`, pode ser necessário executar como Administrador.
- `pycaw` funciona apenas em Windows.
- O campo de letras depende de `API_KEY` do Genius e implementação adicional de scraping/parse.

## 📄 Licença

MIT

---
## Apoie

**Feito com ❤️ por Iago Leal** | [☕ Apoie o criador]

Se este projeto ajudou você, considere apoiar:

- Buy Me a Coffee: https://buymeacoffee.com/psiagoleal

<a href="https://buymeacoffee.com/psiagoleal" target="_blank" rel="noopener">
  <img src="https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png" alt="Buy Me A Coffee" height="41" width="174" />
</a>