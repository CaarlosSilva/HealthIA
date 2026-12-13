# HealthAI - Assistente de educação em saúde

## Informações gerais

| Curso | Disciplina | Ano/Semestre | Grupo |
| --- | --- | --- | --- |
| Engenharia de Computação · PUC Minas | Trabalho Interdisciplinar II (TI 2) | 2026/2 | 7 |

**Aluno:** Carlos Henrique Ferreira da Silva  
**Professor responsável:** Diego Silva Caldeira Rocha

## Resumo

O HealthAI ajuda a entender termos em materiais educativos de saúde e a organizar perguntas para uma consulta. O usuário pode digitar, anexar um documento de texto, fotografar um cartaz ou ditar uma pergunta em português.

## Problema e solução proposta

Uma pessoa que encontra um termo desconhecido em um folheto pode ter dificuldade para copiá-lo e explicar sua dúvida. O MVP recebe a foto do folheto, mostra uma descrição do conteúdo e permite continuar a conversa. O escopo é educacional. Diagnósticos, doses e decisões clínicas individuais ficam fora do projeto.

## Arquitetura e tecnologias

| Entrada | Processamento | Resultado |
| --- | --- | --- |
| Texto ou TXT | JavaScript envia a pergunta, o material e o contexto recente ao Gemini | Explicação no histórico da sessão |
| Imagem ou câmera | O Gemini descreve o conteúdo visual. A descrição é enviada com a pergunta em uma segunda chamada | Descrição e resposta disponíveis para revisão |
| Microfone | O reconhecimento de fala do navegador transcreve o ditado em português | Rascunho editável antes do envio |

A interface usa HTML, CSS e JavaScript puro. A chave pessoal do Gemini, as conversas e os rascunhos ficam em memória na aba.

## Instruções de utilização

1. Com Python 3 instalado, execute `python -m http.server 8000` na raiz deste repositório.
2. Acesse `http://localhost:8000/Codigo/`.
3. Insira sua chave Gemini ou abra **Como pegar a chave?**. Use dados fictícios para demonstrar o funcionamento.

## Estrutura do repositório

- [Código, instruções e roteiro de testes](Codigo/README.md)
- [Contexto, objetivos, escopo e requisitos](Documentacao/README.md)
- [IS Canvas e riscos éticos](Artefatos/IS-Canvas.md)
- [Roteiro de demonstração](Divulgacao/README.md)

## Uso de IA no desenvolvimento

O Codex apoiou a implementação, a documentação e os testes de interface. O roteiro em Codigo/README.md identifica as verificações realizadas e as que dependem de validação pelo aluno.
