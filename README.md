# Detectar-similaridade-fotos

# Sistema de Recomendação por Similaridade de Imagens

## 📋 Descrição do Projeto

Este projeto implementa um sistema de recomendação baseado em similaridade visual de imagens. Utilizando técnicas de Deep Learning, o sistema é capaz de analisar características visuais (como cor, textura e forma) de produtos em imagens e recomendar itens visualmente similares.

O sistema é particularmente útil para e-commerces que desejam oferecer recomendações de produtos com base na aparência visual, indo além dos metadados tradicionais (como preço, marca, etc).

## 🚀 Funcionalidades

- **Extração de Características**: Utiliza a rede neural VGG16 (pré-treinada no ImageNet) para extrair características das imagens
- **Treinamento de Modelo de Similaridade**: Implementa um algoritmo de vizinhos mais próximos (K-Nearest Neighbors) para encontrar imagens similares
- **Interface de Consulta**: Permite ao usuário selecionar uma imagem de referência e receber recomendações de produtos visualmente similares
- **Suporte a Múltiplas Categorias**: As imagens podem ser organizadas em subpastas por categoria ou mantidas em uma única pasta

## 🛠️ Tecnologias Utilizadas

- Python 3.x
- TensorFlow e Keras
- Scikit-learn
- OpenCV
- Matplotlib
- Google Colab (para execução)

## 📁 Estrutura do Projeto

```
/content/
  └── product_images/          # Pasta principal com as imagens
        ├── relogio1.jpg
        ├── relogio2.png
        ├── camiseta1.jpg
        └── subpasta/          # Opcional: subpastas por categoria
             └── sapato1.jpg
```

## 🏁 Como Executar

### Pré-requisitos
- Conta no Google Colab
- Conjunto de imagens de produtos (formatos suportados: JPG, JPEG, PNG)

### Passo a Passo

1. **Abrir o Google Colab**: Acesse [Google Colab](https://colab.research.google.com/) e crie um novo notebook

2. **Copiar o Código**: Copie e cole o código fornecido em uma célula do notebook

3. **Upload das Imagens**:
   - Execute a célula com o código
   - Quando solicitado, faça o upload das imagens para a pasta `/content/product_images`
   - Você pode organizar as imagens em subpastas dentro de `product_images` se desejar

4. **Executar o Sistema**:
   - O código irá automaticamente processar as imagens, extrair características e treinar o modelo de similaridade
   - Após o processamento, o sistema listará as imagens disponíveis para consulta

5. **Fazer uma Consulta**:
   - Digite o número correspondente à imagem que deseja usar como referência
   - O sistema exibirá a imagem de referência e as imagens mais similares encontradas, com uma pontuação de similaridade

## 📊 Exemplo de Uso

1. **Upload de Imagens**: Faça upload de várias imagens de produtos para a pasta `product_images`
2. **Processamento**: O sistema processa cada imagem, extraindo características visuais
3. **Consulta**: Selecione uma imagem de um relógio, por exemplo
4. **Resultados**: O sistema irá retornar outros relógios (ou produtos) visualmente similares, com base nas características extraídas

## ⚙️ Personalização

O sistema pode ser personalizado de várias formas:

- **Ajuste de Parâmetros**: Modifique o tamanho das imagens ou a dimensionalidade dos vetores de características
- **Modelo Diferente**: Substitua a VGG16 por outra arquitetura (ResNet, Inception, etc)
- **Métrica de Similaridade**: Altere a métrica de distância (cosine, euclidiana, etc)

## 🤝 Contribuição

Contribuições são bem-vindas! Sinta-se à vontade para:
- Reportar problemas
- Sugerir novas funcionalidades
- Enviar pull requests



**Nota**: Este sistema foi desenvolvido para fins educacionais e pode ser adaptado para uso em produção com ajustes adicionais.