# 📚 NodeAPI - Biblioteca de Contagem de Palavras

> Projeto desenvolvido no curso **"JavaScript com Node.js: criando sua primeira biblioteca"** da Alura - 10 horas
> 
> 🎓 [Certificado do Curso](https://cursos.alura.com.br/certificate/2fec0d3e-dcfe-47e6-8294-1f936233ae80?lang=pt_BR)

## 📝 Sobre o Projeto

Esta é uma biblioteca em Node.js que processa arquivos de texto e identifica palavras duplicadas em cada parágrafo. O projeto foi desenvolvido para aprender os fundamentos do Node.js, criação de bibliotecas JavaScript, manipulação de arquivos e criação de interfaces de linha de comando (CLI).

## ✨ Funcionalidades

- 🔍 **Leitura de arquivos de texto**: Processa arquivos `.txt` fornecidos pelo usuário
- 📊 **Contagem de palavras**: Analisa e conta a ocorrência de cada palavra em cada parágrafo
- 🔄 **Detecção de duplicatas**: Identifica palavras que aparecem mais de uma vez por parágrafo
- 🧹 **Limpeza de texto**: Remove pontuações e caracteres especiais das palavras
- 💾 **Geração de relatórios**: Salva os resultados em um arquivo de texto
- 🎨 **Interface colorida**: Utiliza cores no terminal para melhorar a experiência do usuário
- ⚡ **CLI interativa**: Interface de linha de comando com opções configuráveis

## 🛠️ Tecnologias Utilizadas

- **Node.js**: Runtime JavaScript
- **ES Modules**: Utilização de `import/export` para modularização
- **Commander.js**: Biblioteca para criar interfaces de linha de comando
- **Chalk**: Biblioteca para estilização de texto no terminal com cores
- **File System (fs)**: API nativa do Node.js para manipulação de arquivos

## 📦 Estrutura do Projeto

```
NodeAPI/
├── arquivos/               # Arquivos de texto para processamento
│   ├── texto-aprendizado.txt
│   ├── texto-kanban.txt
│   └── texto-web.txt
├── resultados/             # Pasta onde os resultados são salvos
│   └── resultado.txt
├── src/                    # Código fonte da aplicação
│   ├── cli.js             # Interface de linha de comando
│   ├── index.js           # Lógica principal de contagem
│   ├── helpers.js         # Funções auxiliares
│   └── erros/
│       └── funcoesErro.js # Tratamento de erros
├── package.json            # Configurações e dependências
└── README.md              # Documentação do projeto
```

## 🚀 Como Utilizar

### Pré-requisitos

- Node.js instalado (versão 14 ou superior)
- npm ou yarn para gerenciar pacotes

### Instalação

1. Clone ou baixe o repositório
2. Navegue até a pasta do projeto
3. Instale as dependências:

```bash
npm install
```

### Execução

Para processar um arquivo de texto, utilize o seguinte comando:

```bash
node src/cli.js -t <caminho-do-arquivo> -d <caminho-destino>
```

**Exemplo prático:**

```bash
node src/cli.js -t ./arquivos/texto-aprendizado.txt -d ./resultados
```

### Opções Disponíveis

- `-t, --texto <string>`: Caminho do arquivo de texto a ser processado
- `-d, --destino <string>`: Caminho da pasta onde o arquivo de resultado será salvo
- `-V, --version`: Exibe a versão da aplicação
- `-h, --help`: Exibe informações de ajuda

## 🔧 Como Funciona

### 1. **Processamento do Texto**

A função `contaPalavras()` realiza as seguintes operações:
- Converte todo o texto para minúsculas
- Divide o texto em parágrafos (separados por `\n`)
- Para cada parágrafo, divide em palavras individuais

### 2. **Limpeza e Contagem**

- Remove pontuações e caracteres especiais de cada palavra
- Filtra palavras com menos de 3 caracteres
- Conta quantas vezes cada palavra aparece em cada parágrafo

### 3. **Identificação de Duplicatas**

- Filtra apenas as palavras que aparecem mais de uma vez
- Organiza os resultados por parágrafo

### 4. **Geração do Relatório**

- Cria um arquivo `resultado.txt` na pasta de destino
- Lista as palavras duplicadas encontradas em cada parágrafo
- Exibe mensagens coloridas de sucesso ou erro no terminal

## 📄 Exemplo de Saída

```
Palavras duplicadas no parágrafo 1: mundo, essa, para
Palavras duplicadas no parágrafo 2: aprendizado, contínuo, conhecimento
Palavras duplicadas no parágrafo 3: que, são, desenvolvimento
```

## 🎓 Conceitos Aprendidos

Durante o desenvolvimento deste projeto, foram explorados:

- ✅ Criação de módulos em JavaScript (ES Modules)
- ✅ Manipulação de arquivos com o módulo `fs` do Node.js
- ✅ Uso de Promises e async/await
- ✅ Tratamento de erros customizado
- ✅ Criação de CLI com Commander.js
- ✅ Estilização de terminal com Chalk
- ✅ Manipulação de strings e arrays
- ✅ Processamento de texto e análise de dados
- ✅ Boas práticas de organização de código
- ✅ Uso de callbacks e programação assíncrona

## 🔍 Tratamento de Erros

O projeto inclui tratamento de erros personalizado:

- **Arquivo não encontrado**: Exibe mensagem clara quando o arquivo de entrada não existe
- **Erros de leitura/escrita**: Trata erros relacionados à manipulação de arquivos
- **Validação de parâmetros**: Verifica se os caminhos de origem e destino foram fornecidos

## 📚 Dependências

```json
{
  "chalk": "^5.6.2",
  "commander": "^14.0.2"
}
```

## 🤝 Contribuindo

Este é um projeto educacional desenvolvido durante o curso da Alura. Sinta-se à vontade para fazer fork, estudar o código e adaptá-lo às suas necessidades!

## 📄 Licença

ISC

## 👨‍💻 Autor

Desenvolvido durante o curso de Node.js da Alura.

---

⭐ **Projeto desenvolvido com fins educacionais** ⭐
