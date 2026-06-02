# client-ngrok

Este repositório contém um cliente Python desenvolvido para monitorar e registrar métricas de streaming de vídeo (DASH/MPD) utilizando FFmpeg e ngrok. O objetivo principal é capturar dados de performance e rede para análise de Qualidade de Experiência (QoE).

🚀 Funcionalidades
Captura de Streaming: Utiliza o FFmpeg para processar manifestos DASH (.mpd).
Registro de Métricas: Coleta dados como bitrate, frames, RTT (mínimo, médio e máximo), perda de pacotes e dimensões do vídeo.
Logs Detalhados: Gera arquivos CSV para análise de dados e arquivos de texto para logs de execução.
Containerização: Inclui suporte a Docker para facilitar o deploy e execução do ambiente de testes.

📂 Estrutura de Arquivos
client.py: Script principal que gerencia a conexão com o streaming e a coleta de dados.
Dockerfile: Arquivo de configuração para criar a imagem Docker do ambiente.
arquivo.csv: Arquivo onde as métricas de rede e vídeo são salvas de forma estruturada.
registro_logs.txt: Log de eventos e histórico de vídeos assistidos/monitorados.
video_1.mp4: Exemplo de saída ou arquivo de vídeo utilizado nos testes.


🛠️ Pré-requisitosPara rodar o projeto localmente, você precisará de:


Python 3.x
FFmpeg instalado e configurado no PATH do sistema.
ngrok (caso precise expor ou acessar o endpoint de streaming).

💻 Como UsarExecução Local
Clone o repositório:
bash12   git clone https://github.com/loyoladesa/client-ngrok.git
   cd client-ngrok
Certifique-se de que a URL do vídeo no client.py está correta:
   url_video = "https://qoernp.ngrok.app/dash/manifest.mpd"
Execute o script:
   python3 client.pyExecução via Docker
Construa a imagem:
   docker build -t client-ngrok .
Execute o container:
   docker run -it client-ngrok
   
 
👤 Autor
Sidney Loyola de Sá - Versão 1.0