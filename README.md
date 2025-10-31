```markdown
# 🎵 Remote Media Control (Python + Flask)

Controle a reprodução de mídia do seu Windows via navegador (iOS/Android/PC) com uma interface web elegante e funcionalidades avançadas como capa do álbum e letras.

![Interface Demo](https://via.placeholder.com/800x500.png?text=Remote+Media+Control+Interface)

## ✨ Funcionalidades

- **Controles Básicos:** Play/Pause, Próxima Faixa, Faixa Anterior
- **Controle de Volume:** Slider interativo para ajuste do volume do sistema
- **Informações da Música:** Exibe título, artista e capa do álbum (auto-detectado)
- **Letras Integradas:** Busca automática de letras via Genius API
- **Interface Responsiva:** Compatível com dispositivos móveis e desktop
- **Zero Instalação:** Basta um navegador moderno

## 📦 Pré-requisitos

- Python 3.10+
- Windows 10/11
- Aplicativo de música em execução (YouTube Music, Apple Music, Spotify, etc.)
- Dispositivos na mesma rede local

## 🚀 Instalação

1. **Clone o repositório:**
```bash
git clone https://github.com/seu-usuario/remote-media-control.git
cd remote-media-control
```

2. **Crie um ambiente virtual (recomendado):**
```bash
python -m venv venv
venv\Scripts\activate
```

3. **Instale as dependências:**
```bash
pip install -r requirements.txt
```

4. **Configure a API do Genius (opcional para letras):**
   - Crie uma conta em [Genius API](https://genius.com/api-clients)
   - Gere um token de acesso
   - Crie um arquivo `.env` na raiz do projeto:
```ini
GENIUS_API_KEY=seu_token_aqui
```

## 🖥 Uso

1. **Inicie o servidor:**
```bash
python server.py
```

2. **Acesse o painel de controle:**
   - Abra seu navegador em qualquer dispositivo na mesma rede
   - Acesse: `http://[IP_DO_PC]:5000`
   
   **Exemplo:** `http://192.168.1.100:5000`

3. **(Opcional)** Fixe no iOS:
   - No Safari: Compartilhar → "Adicionar à Tela de Início"

## ⚙ Configuração

### Personalização Avançada
| Arquivo               | Descrição                          |
|-----------------------|-----------------------------------|
| `templates/player.html` | Interface web (HTML/CSS/JS)      |
| `static/styles.css`   | Estilos personalizados           |
| `config.json`         | Configurações do servidor        |

### Variáveis de Ambiente
```ini
# .env
GENIUS_API_KEY=your_api_key_here  # Para letras
SERVER_IP=0.0.0.0                # IP de binding
PORT=5000                         # Porta do servidor
```

## 🛠 Técnicas Utilizadas

- **Media Keys Simulation:** Biblioteca `keyboard` para controle global de mídia
- **Volume Control:** Integração com Windows Audio Session via `pycaw`
- **Web Interface:** Flask + Bootstrap 5 para UI responsiva
- **Lyrics API:** Integração com Genius.com para busca de letras

## 📝 Notas Técnicas

1. **Compatibilidade de Players:**
   - Funciona com qualquer player que responda a teclas de mídia globais
   - Melhor experiência com navegadores (YouTube Music, Spotify Web)

2. **Segurança:**
   - Mantenha o uso apenas em redes locais confiáveis
   - Não exponha a porta 5000 à internet pública

3. **Limitações Conhecidas:**
   - Capa do álbum não funciona com Apple Music desktop
   - Letras requerem conta no Genius API

## 📄 Licença

Este projeto é licenciado sob a Licença MIT - veja [LICENSE](LICENSE) para detalhes.

---

**Feito com ❤️ por Iago Leal** | [☕ Apoie o criador](https://www.buymeacoffee.com/psiagoleal)
```