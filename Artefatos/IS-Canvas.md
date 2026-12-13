# IS Canvas — HealthAI
Canvas elaborado para este MVP. O Canvas da Atividade I e o modelo de campos da coordenação não foram fornecidos para comparação.

| Elemento | Decisão de produto |
| --- | --- |
| Problema | Linguagem técnica em materiais de saúde dificulta a preparação para consultas. |
| Usuários | Pessoas que desejam entender termos e estudantes que experimentam o sistema com exemplos fictícios. |
| Partes interessadas | Usuário, dupla desenvolvedora, docente avaliador, profissional de saúde que revisa orientações e provedores de IA. |
| Proposição de valor | Transformar perguntas e materiais educativos em explicações simples e perguntas que a pessoa possa levar à consulta. |
| Entradas | Texto digitado, ditado revisado, TXT, imagem anexada ou foto capturada com permissão. |
| Saídas | Transcrição editável, descrição visual identificada e resposta educacional contextualizada no chat. |
| Conhecimento e dados | Modelos pré-treinados pelos provedores. Contexto fornecido pelo usuário. O MVP não treina modelos nem consulta prontuários. |
| Arquitetura | Microfone → reconhecimento de fala → rascunho. Câmera ou arquivo de imagem → revisão de envio → modelo de visão → descrição. Texto, TXT ou descrição + contexto recente → modelo de linguagem → histórico da aba. |
| Recursos e custos | Hospedagem estática, navegador compatível, internet e chave pessoal do Gemini e cota disponível. Uma imagem exige duas chamadas de API. |
| Responsabilidade humana | Usuário revisa entradas e confere resultados. A equipe testa falhas e clareza. Decisões clínicas exigem avaliação profissional. |
| Indicadores propostos | Contar fluxos concluídos por modalidade, termos transcritos incorretamente, descrições visuais incorretas e respostas clínicas indevidas no roteiro do README. Medir com exemplos fictícios e registrar resultados antes da apresentação. |

## Riscos e mitigação
| Serviço | Risco específico | Controle e limite residual |
| --- | --- | --- |
| Texto | Resposta convincente porém errada, prescrição indevida ou viés de linguagem | Instrução de recusa clínica, aviso de revisão profissional e testes com pedidos fora de escopo. Instruções podem falhar. |
| Visão | Foto com identificadores, leitura errada de texto pequeno, interpretação enviesada de aparência | Prévia local, remoção antes do envio, confirmação, restrição a material educativo e descrição exibida para comparação. Identificadores não são removidos automaticamente. |
| Fala | Erros por sotaque ou ruído, exposição de voz e transcrição incorreta de termos | Aviso antes da ativação, permissão do navegador, botão para parar, edição manual e envio separado. A disponibilidade depende do navegador. |
| Sessão e serviços externos | Exposição de informação sensível no histórico ou nos provedores | Exemplos fictícios, revisão antes de enviar, memória volátil, chave por testador e ausência de gravação de áudio pelo aplicativo. A política do provedor também se aplica. |

## Critério de aceitação
Em navegador compatível, completar uma consulta por texto, uma com material visual e uma por ditado revisado. Recuperar cada conversa na mesma sessão, cancelar um envio sensível e preservar o rascunho após falha de API. Validar precisão e adequação com revisão humana.

