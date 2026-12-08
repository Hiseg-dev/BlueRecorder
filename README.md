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
- [FFmpeg](https://ffmpeg.org/) disponível no `PATH` (essencial para a gravação) — veja [Solução de problemas → FFmpeg não encontrado](#ffmpeg-não-encontrado-no-path)

> Sem o FFmpeg no `PATH` a interface abre, mas o botão de gravar não produz arquivo.

## Instalando o FFmpeg no Windows

O FFmpeg é necessário para gravar. Há **dois caminhos completos** para instalar e
configurar o `PATH` — **Interface gráfica** e **PowerShell** — em
[Solução de problemas → FFmpeg não encontrado](#ffmpeg-não-encontrado-no-path).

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
- **"FFmpeg não encontrado"**: escolha um dos dois caminhos completos abaixo
  (**Interface gráfica** ou **PowerShell**) para instalar e configurar o `PATH`.
- **Microfone sem som**: verifique *Configurações → Privacidade → Microfone* e permita
  que aplicativos de área de trabalho acessem o microfone.

### FFmpeg não encontrado no PATH

O app usa o `ffmpeg.exe` do sistema. Escolha **um** dos caminhos abaixo — cada um é
**completo**: baixar, extrair, adicionar ao `PATH` e verificar.

#### Caminho 1 — Interface gráfica

1. **Baixar:** acesse https://www.gyan.dev/ffmpeg/builds/ e baixe
   `ffmpeg-release-essentials.zip` (seção *release builds*).
2. **Extrair:** clique com o botão direito no `.zip` → *Extrair Tudo...* para
   `C:\ffmpeg`. O zip traz uma subpasta com a versão; ajuste para que o executável
   fique em `C:\ffmpeg\bin\ffmpeg.exe`.
3. **Adicionar ao PATH:** pressione `Win`, digite **"variáveis de ambiente"** e abra
   *Editar as variáveis de ambiente do sistema* → **Variáveis de Ambiente...** → em
   *Variáveis do usuário* selecione **`Path`** → **Editar...** → **Novo** → cole
   `C:\ffmpeg\bin` → **OK** em todas as janelas.
4. **Verificar:** feche e reabra o terminal (ou o `run.bat`) e rode:

```bat
ffmpeg -version
where ffmpeg
```

Se aparecer a versão do FFmpeg, está pronto.

#### Caminho 2 — PowerShell

Cole o bloco abaixo no PowerShell. Ele **baixa, extrai, adiciona ao `PATH` do usuário
e verifica** na mesma sessão:

```powershell
$zip  = "$env:TEMP\ffmpeg.zip"
$dest = "C:\ffmpeg"

# 1) Baixar
Invoke-WebRequest -Uri "https://www.gyan.dev/ffmpeg/builds/ffmpeg-release-essentials.zip" -OutFile $zip

# 2) Extrair
Expand-Archive -Path $zip -DestinationPath $dest -Force

# 3) Localizar a pasta bin (o zip traz uma subpasta com a versao)
$bin = (Get-ChildItem $dest -Recurse -Filter ffmpeg.exe | Select-Object -First 1).DirectoryName

# 4) Adicionar ao PATH do usuario (se ainda nao estiver)
$old = [Environment]::GetEnvironmentVariable("Path", "User")
if ($old -notlike "*$bin*") {
    [Environment]::SetEnvironmentVariable("Path", "$old;$bin", "User")
}

# 5) Recarregar o PATH nesta sessao e verificar
$env:Path = [Environment]::GetEnvironmentVariable("Path", "Machine") + ";" +
            [Environment]::GetEnvironmentVariable("Path", "User")
ffmpeg -version
```

> Evite `setx PATH "%PATH%;..."`: ele tem limite de ~1024 caracteres e pode
> **truncar** o seu PATH existente.
