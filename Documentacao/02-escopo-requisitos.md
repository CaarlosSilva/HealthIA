# Escopo e requisitos

## Escopo da solução

Aplicação web educacional com texto, visão e reconhecimento de fala. A versão usa os periféricos do dispositivo, sem hardware dedicado.

## Fora do escopo

Diagnóstico, prescrição, interpretação clínica de exames, prontuário e armazenamento permanente de conversas.

## Requisitos funcionais

| ID | Requisito | Prioridade | Critério observável |
| --- | --- | --- | --- |
| RF-01 | Configurar chave pessoal Gemini | Alta | Exibir campo e guia de obtenção ao abrir a página |
| RF-02 | Receber pergunta e documento TXT | Alta | Mostrar a resposta no chat |
| RF-03 | Analisar foto ou imagem anexada | Alta | Exibir a descrição junto da resposta |
| RF-04 | Transcrever o ditado | Alta | Permitir editar ou descartar o texto antes do envio |
| RF-05 | Gerenciar conversas da sessão | Alta | Criar, alternar e excluir conversas após confirmação |
| RF-06 | Revisar compartilhamento | Alta | Permitir cancelar o envio à API |

## Requisitos não funcionais

| ID | Requisito | Prioridade | Critério observável |
| --- | --- | --- | --- |
| RNF-01 | Privacidade | Alta | Manter chave e histórico apenas na memória da aplicação |
| RNF-02 | Usabilidade | Média | Identificar botões por dicas de mouse e foco de teclado |
| RNF-03 | Recuperação de falha | Alta | Informar erro de API e preservar o rascunho |
| RNF-04 | Transparência | Alta | Identificar respostas de IA e informar o risco de imprecisão |

## Restrições

A análise depende de conexão, chave válida e cota do Gemini. Câmera e microfone exigem permissão e contexto seguro. O ditado depende do suporte do navegador.

## Critérios de sucesso

Concluir uma interação por modalidade com material fictício, revisar a transcrição antes de enviar, comparar a descrição visual com a imagem original e retomar a conversa no histórico. Registrar também o comportamento com permissão negada ou chave inválida. O [roteiro de testes](../Codigo/README.md) orienta a validação.
