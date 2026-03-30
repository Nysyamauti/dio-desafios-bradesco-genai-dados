# Projeto de Assistente de Voz com Whisper e Google Gemini

## Link do projeto

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nysyamauti/dio-desafios-bradesco-genai-dados/blob/main/voice-chatgpt-whisper-python/notebooks/Assistente_de_Voz_com_Whisper_e_Gemini.ipynb)

## Contexto
<p style="text-align:justify">Este é um projeto baseado em um projeto desafio do Bootcamp "Bradesco - GenAI & Dados" na DIO, que envolve codificiação com Python para realizar:
<ul>
    <li>Gravação de Áudio + JavaScript usando a "MediaStream Recording API";</li> 
    <li>Transcrição de áudio com Whisper;</li>
    <li>Análise de Sentimento com Gemini;</li>
</ul>

O projeto foi desenhado para rodar no Google Colab devido a necessidade de GPU para o Whisper e Gemini.</p>

## Por que o Gemini não funciona?
<p style="text-align:justify">No contexto de codificação + Gemini (ou qualquer outra IA) é obrigatório construir uma chave de API. Ela é basicamente uma senha secreta para permitir a ligação da IA no seu código para assim garantir o funcionamento durante a execução (por exemplo: exigir uma leitura própria da IA acerca de um áudio).
Os seguintes passos devem ser seguidos:
<ol>
    <li>Na barra lateral esquerda, selecione o símbolo em formato de chave. Na tela deve aparecer um layout chamado Secrets</li>
    <li>Vá no seu Google AI Studio e crie uma chave de API;</li>
    <li>Copie a senha secreta do seu Gemini e clique em "Adicionar novo secret;</li>
    <li>De um nome secreto a sua chave, por exemplo, "GOOGLE_API_KEY". Depois, só salvar e utiliza-lo.</li>
</ol></p>