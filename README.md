# Conversor de Texto para SRT

Ferramenta web para converter texto simples em arquivos de legenda no formato **SRT** (SubRip Subtitle). Ideal para criadores de conteúdo que precisam gerar legendas a partir de roteiros ou transcrições.

## Funcionalidades

- **Conversão automática** de texto para o formato SRT com timestamps calculados
- **Quebra inteligente** de frases longas, priorizando pontuação (`.` `,` `!` `?`) como ponto de corte para manter a naturalidade
- **Cálculo de duração** baseado na velocidade de narração (caracteres por segundo)
- **Download direto** do arquivo `.srt` com nome personalizável
- **Copiar para clipboard** com um clique
- **Atalho de teclado**: `Ctrl + Enter` para converter rapidamente
- **Design responsivo** que funciona em desktop e dispositivos móveis

## Como Usar

1. Abra o arquivo `converter-srt.html` em qualquer navegador moderno
2. Cole ou digite o texto no campo de entrada (cada linha vira um bloco de legendas)
3. Ajuste os parâmetros conforme necessário:
   - **Máximo de caracteres por legenda** — limite de caracteres antes de quebrar a legenda (padrão: 400)
   - **Velocidade de narração** — caracteres por segundo da fala (padrão: 12)
   - **Intervalo entre legendas** — tempo de pausa entre uma legenda e outra (padrão: 1.5s)
   - **Duração mínima** — tempo mínimo que cada legenda fica na tela (padrão: 1.0s)
4. Clique em **Converter para SRT**
5. Copie o resultado ou faça o download do arquivo `.srt`

## Como Funciona a Quebra Inteligente

Quando uma linha de texto excede o limite de caracteres, o algoritmo busca o melhor ponto de corte na seguinte ordem de prioridade:

1. **Pontuação** (`. , ! ?`) — procura o sinal de pontuação mais próximo do limite, varrendo de trás pra frente até 40% do limite máximo
2. **Espaço** — se não houver pontuação na janela de busca, corta no espaço mais próximo para não partir palavras
3. **Limite exato** — último recurso, corta na posição exata do limite (raro)

Isso garante que as legendas tenham pausas naturais, acompanhando a cadência da fala.

## Estrutura do Projeto

```
text-to-srt/
└── converter-srt.html   # Aplicação completa (HTML + CSS + JS em arquivo único)
```

Não há dependências externas, frameworks ou necessidade de servidor. Basta abrir o HTML no navegador.

## Formato SRT

O formato de saída segue o padrão SRT:

```
1
00:00:00,000 --> 00:00:05,250
Texto da primeira legenda.

2
00:00:06,750 --> 00:00:11,000
Texto da segunda legenda.
```

Cada bloco contém: número sequencial, intervalo de tempo (início --> fim) e o texto da legenda.

## Tecnologias

- HTML5
- CSS3 (layout responsivo com Grid e Flexbox)
- JavaScript vanilla (sem dependências)

## Licença

Uso livre.
