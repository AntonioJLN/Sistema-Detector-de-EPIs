# 🦺 Detector de EPIs — YOLOv8 + Google Colab

Interface web para **detectar Equipamentos de Proteção Individual (EPIs)** em imagens usando **visão computacional com YOLOv8**. Todo o processamento roda na GPU gratuita do **Google Colab**, sem precisar instalar nada no seu computador.

## ✨ Funcionalidades

- 🧠 **Treinar** um modelo YOLOv8 com o seu próprio dataset.
- 📦 **Carregar** um modelo já treinado (`.pt`), sem precisar do dataset.
- 🖼️ **Pré-visualizar** as imagens escolhidas antes de analisar.
- 🔍 **Detectar** EPIs em uma ou várias imagens de uma vez.
- 📝 **Descrição em português** ao lado de cada imagem, com o tipo de EPI, a quantidade e a porcentagem de confiança.
- 💾 **Baixar** todas as imagens analisadas em um arquivo `.zip`.

### EPIs reconhecidos

| Classe do modelo | Português |
|---|---|
| `helmet` | Capacete |
| `vest` | Colete |
| `gloves` | Luvas |
| `boots` | Botas |
| `goggles` | Óculos de proteção |
| `mask` | Máscara |

> O texto desenhado dentro da imagem continua em inglês, pois vem do modelo. A descrição ao lado da imagem é que mostra tudo em português.

## 📁 Estrutura do projeto

```
├── Detector_EPIs_Colab.ipynb      # Notebook que inicia tudo no Colab
└── Detector_EPIs_Interface.zip    # Pacote com a interface e a API
    ├── backend/
    │   └── main.py                # API em Python (FastAPI + YOLOv8)
    ├── frontend/
    │   ├── index.html             # Estrutura da página
    │   ├── style.css              # Visual
    │   └── script.js              # Lógica da interface
    └── README.txt
```

## ✅ O que você precisa

- Uma conta Google com acesso ao [Google Colab](https://colab.research.google.com/).
- **Para treinar:** um dataset no formato YOLO, compactado em `.zip`, contendo imagens, rótulos e o arquivo `data.yaml`.
- **Para apenas detectar:** um modelo treinado em formato `.pt`.

## 🚀 Como iniciar

1. Baixe os dois arquivos deste repositório: `Detector_EPIs_Colab.ipynb` e `Detector_EPIs_Interface.zip`.
2. Abra o notebook no Google Colab (**Arquivo → Fazer upload de notebook**).
3. Ative a GPU: **Ambiente de execução → Alterar tipo de ambiente de execução → T4 GPU**.
4. Execute a **célula 1** para instalar as dependências.
5. Execute a **célula 2** e, quando o seletor aparecer, envie o `Detector_EPIs_Interface.zip`.
6. Execute a **célula 3**. Ela vai exibir o link **Abrir Detector de EPIs**.
7. Clique no link para abrir a interface em uma nova aba.

> ⚠️ Mantenha a sessão do Colab aberta enquanto estiver usando a interface.

## 🖥️ Como usar a interface

### 01 · Treinar modelo

1. Clique em **Escolher arquivo** e selecione o `.zip` do dataset YOLO.
2. Clique em **Enviar dataset**.
3. Configure épocas, tamanho da imagem e batch.
4. Clique em **Iniciar treinamento** e aguarde o status mudar para **Treinamento concluído**.

Ao terminar, o modelo treinado é carregado automaticamente.

> 💡 Para só testar se tudo funciona, use **1 ou 2 épocas**. Esse treino curto não mede a qualidade real do modelo.

### 02 · Detectar EPIs

1. Se você acabou de treinar, o modelo já está carregado. Se já tem um `.pt`, selecione-o e clique em **Carregar modelo**.
2. Clique em **Escolher imagens para analisar** e selecione uma ou mais fotos. As miniaturas aparecem para você conferir.
3. Ajuste a **confiança mínima** e o **tamanho da imagem**.
4. Clique em **Analisar imagens**.

Ao lado de cada imagem analisada aparece a descrição com os EPIs detectados, a quantidade e a porcentagem de confiança.

### 03 · Resultados

Veja as imagens processadas na sessão, com a descrição de cada uma. Use **Atualizar lista** para recarregar e **Baixar resultados (.zip)** para baixar todas as imagens anotadas.

## ⚙️ Parâmetros

| Parâmetro | O que faz |
|---|---|
| **Épocas** | Quantos ciclos de treinamento. Mais épocas podem melhorar o aprendizado, mas demoram mais. |
| **Batch** | Quantas imagens são processadas por vez. Se der erro de memória CUDA, reduza de 16 para 8 ou 4. |
| **Tamanho da imagem** | Resolução usada. Valores maiores ajudam com objetos pequenos, mas gastam mais memória e tempo. |
| **Confiança mínima** | Filtro que descarta detecções com certeza abaixo do valor escolhido. |

### Sobre a confiança mínima

O modelo **infere** o que há na imagem e estima o quão certo está, em porcentagem. A confiança mínima é um corte sobre esse número:

- **Valor baixo (10 a 30%):** mostra mais detecções, mas pode marcar objetos errados.
- **Valor alto (70 a 90%):** mostra só o que o modelo tem muita certeza, mas pode deixar EPIs sem detectar.

Itens menores e mais difíceis de ver, como luvas e botas, costumam ter confiança menor e somem primeiro quando o valor sobe. Na maioria dos casos, algo entre **25% e 50%** funciona bem.

## 🛠️ Solução de problemas

| Problema | O que fazer |
|---|---|
| O Colab desconectou | Execute novamente as células 1, 2 e 3. |
| A interface não abre | Confira o log em `/content/detector_epi_server.log`. |
| Erro de memória CUDA no treino | Reduza o batch para 8 ou 4. |
| Atualizei o projeto e nada mudou | Reenvie o `.zip` na célula 2, rode a célula 3 e use Ctrl+F5 no navegador. |
| Treinamento muito lento | Confirme que a GPU T4 está ativa no Colab. |

## ⚠️ Observações importantes

- Os arquivos em `/content` do Colab são **temporários**. Ao encerrar ou perder a sessão, eles podem ser apagados. **Baixe o modelo e os resultados importantes.**
- O link da interface só funciona enquanto a sessão e o servidor estiverem ativos. **Não compartilhe esse link publicamente.**
- Esta ferramenta **não substitui a conferência humana** de EPIs e não deve ser a única base para decisões de segurança do trabalho.

## 🧰 Tecnologias

- [YOLOv8 (Ultralytics)](https://docs.ultralytics.com/) — detecção de objetos
- [FastAPI](https://fastapi.tiangolo.com/) + Uvicorn — API
- HTML, CSS e JavaScript — interface
- Google Colab — ambiente de execução com GPU

## 📄 Licença

Defina aqui a licença do seu projeto (por exemplo, MIT).
