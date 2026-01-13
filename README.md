               
🎙️ O sistema grava áudio diretamente no navegador, converte voz em texto com Whisper, envia a transcrição para um modelo da OpenAI e retorna a resposta em áudio, criando um fluxo completo de interação por voz.
===============================================================================================

## FLUXO

1️⃣Captura áudio do microfone.
    O trecho em JavaScript (RECORD) usa a MediaRecorder API do navegador para gravar o áudio.
    Esse áudio é convertido em base64 e enviado de volta para o Python.
    A função record() salva o áudio em um arquivo .wav (request_audio.wav).

2️⃣ Envia para o Whisper API da OpenAI para transcrição.(Speech-to-Text)
    O arquivo gravado é passado para o modelo Whisper.
    Aqui o áudio é transformado em texto na língua definida.

3️⃣ Envia o texto transcrito para o ChatGPT API.
    O texto transcrito é enviado como mensagem do usuário.
    O GPT gera uma resposta contextual

4️⃣Converte a resposta em áudio com gTTS e reproduz.
    A resposta do GPT é convertida em áudio com gTTS.
    O áudio é reproduzido com

====================================================================================================

## 🧠 IA Generativa 
- Para usar a **OpenAI API**, é necessário possuir um **token válido**. - Caso não tenha, é possível simular o fluxo utilizando funções *mock* para testes.