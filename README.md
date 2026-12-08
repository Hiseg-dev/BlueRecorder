# Blue Recorder

Gravador de tela para Windows com interface em PyQt6, motor de captura em FFmpeg,
ícone na bandeja do sistema e inicialização automática com o Windows.

![Janela principal](docs/screenshots/main-window.png)

## Recursos

- Captura de tela cheia ou de uma **região selecionada** com o mouse
- Formatos de saída: **MP4, MKV, AVI, WEBM**
- Gravação **com ou sem áudio** (microfone ou som do sistema)
- Cronômetro em tempo real durante a gravação
- Configurações avançadas de **FPS, bitrate e preset de vídeo**
- **Ícone na bandeja do sistema (tray)** com menu de acesso rápido
- **Iniciar com o Windows** (registro automático no sistema, opcional)
- Minimiza para a bandeja ao fechar a janela

## Capturas de tela

| Gravando | Configurações |
| --- | --- |
| ![Gravando](docs/screenshots/recording.png) | ![Configurações](docs/screenshots/settings-dialog.png) |

## Requisitos

- Windows 10/11
- Python 3.10 ou superior
- [FFmpeg](https://ffmpeg.org/) disponível no `PATH` (essencial para a gravação) — veja [Instalando o FFmpeg no Windows](#instalando-o-ffmpeg-no-windows)

> Sem o FFmpeg no `PATH` a interface abre, mas o botão de gravar não produz arquivo.

## Instalando o FFmpeg no Windows

O app usa o `ffmpeg.exe` do sistema. Siga os passos abaixo uma única vez.

### 1. Baixar

1. Acesse **https://www.gyan.dev/ffmpeg/builds/** (builds oficiais para Windows).
2. Baixe o pacote **`ffmpeg-release-essentials.zip`** (na seção *release builds*).
   - Alternativa: em https://ffmpeg.org/download.html → *Windows* → escolha um build.

### 2. Extrair

1. Extraia o `.zip` para uma pasta fixa e sem espaços, por exemplo:
   `C:\ffmpeg`
2. Dentro dela deve existir uma pasta `bin` com os executáveis:
   `C:\ffmpeg\bin\ffmpeg.exe`, `ffprobe.exe`, `ffplay.exe`.

> Ajuste o caminho conforme o nome da pasta extraída. O importante é localizar a
> pasta que contém o `ffmpeg.exe`.

### 3. Adicionar ao PATH (variável de ambiente)

**Opção A — Interface gráfica**

1. Pressione `Win`, digite **"variáveis de ambiente"** e abra
   *Editar as variáveis de ambiente do sistema*.
2. Clique em **Variáveis de Ambiente...**
3. Em *Variáveis do usuário* (ou *do sistema*), selecione **`Path`** → **Editar...**
4. Clique em **Novo** e cole o caminho da pasta `bin`, ex.: `C:\ffmpeg\bin`.
5. Confirme com **OK** em todas as janelas.

**Opção B — PowerShell (rápido)**

Adiciona ao `Path` do usuário sem abrir telas (feche e reabra o terminal depois):

```powershell
$bin = "C:\ffmpeg\bin"
$old = [Environment]::GetEnvironmentVariable("Path", "User")
if ($old -notlike "*$bin*") {
    [Environment]::SetEnvironmentVariable("Path", "$old;$bin", "User")
}
```

> Evite `setx PATH "%PATH%;..."`: ele tem limite de ~1024 caracteres e pode
> **truncar** o seu PATH existente.

### 4. Verificar

Feche e reabra o terminal (e o explorador de arquivos) para o novo `PATH` valer,
depois rode:

```bat
ffmpeg -version
```

Se aparecer a versão do FFmpeg, está pronto. Você também pode confirmar o caminho com:

```bat
where ffmpeg
```

## Como executar

### Forma rápida (recomendada)

Execute o `run.bat`. Ele:

1. Verifica o Python;
2. Cria/valida o ambiente virtual `.venv` (recriando se estiver corrompido);
3. Instala as dependências do `requirements.txt`;
4. Checa o FFmpeg e as DLLs do PyQt6;
5. Inicia a aplicação.

```bat
run.bat
```

### Forma manual

```bat
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

Para iniciar já minimizado na bandeja:

```bat
python main.py --tray
```

## Bandeja do sistema e inicialização automática

O ícone na bandeja oferece:

- **Mostrar Janela** / ocultar ao clicar ou dar duplo clique no ícone;
- **Iniciar / Parar Gravação** sem abrir a janela;
- **Iniciar com o Windows** (chave `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`);
- **Sair**.

O início automático também pode ser ligado/desligado em **Configurações → Iniciar com o Windows (bandeja)**.
Ao iniciar com o Windows, o app sobe oculto diretamente na bandeja.

## Estrutura do projeto

```
BlueRecorder/
├── assets/                 # Ícones (png/ico)
├── docs/
│   └── screenshots/        # Prints demonstrativos
├── audio_bridge.py         # Ponte de áudio do sistema
├── audio_manager.py        # Detecção/gestão de dispositivos de áudio
├── autostart.py            # Registro de início automático no Windows
├── main.py                 # Interface (janela, tray, diálogo)
├── recorder.py             # Thread de gravação via FFmpeg
├── settings_manager.py     # Persistência de configurações
├── styles.py               # Tema/estilos (QSS)
├── requirements.txt
└── run.bat                 # Inicializador com checagens
```

## Solução de problemas

- **O app não abre pelo `run.bat`**: o `.venv` pode estar apontando para um Python
  removido. O `run.bat` já recria o ambiente automaticamente nesse caso.
- **"FFmpeg não encontrado"**: instale o FFmpeg e adicione a pasta `bin` ao `PATH`.
- **Microfone sem som**: verifique *Configurações → Privacidade → Microfone* e permita
  que aplicativos de área de trabalho acessem o microfone.
