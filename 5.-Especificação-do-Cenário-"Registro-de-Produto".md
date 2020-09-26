Caso de Registra Produto - Visão Tutor
===
| Identificador | UC003 |
| ------------------- | ------------------- |
| Nome | Registra Produto |
| Atores | Tutor (Principal) |
| Sumário | Permitir que o Tutor registre um produto para vender na plataforma |
| Complexidade | Alta |
| Pré-condições | O tutor deve estar logado na plataforma |
| Pós-condições | O produto é registrado no sistema e fica disponível para que usuários pesquisem e o comprem |
| Pontos de Inclusão | Não há |
| Pontos de Extensão | Não há |


***


## `Fluxo Principal`

| Ações do Ator | Ações do Sistema |
| -- | -- |
| 1. Tutor informa nome e descrição do produto a ser disponibilizado para venda na plataforma | 2. Sistema busca por nome se já há algum produto com o nome solicitado registrado <br/><br/> 3. Sistema disponibiliza um recurso para upload da vídeo-aula |
| 4. Tutor faz o upload do produto e de um preview da aula a ser vendida no aplicativo | 5. Sistema verifica se os arquivos enviados são vídeos (.mp4) <br/><br/> 6. Sistema armazena os dados do produto <br/><br/> 7. Sistema exibe termo de compromisso com a plataforma G Lessons and Coaching |
| 8. Tutor aceita os termos estabelecidos pela plataforma | 9. Sistema armazena o aceite, cria um número de ID para o produto e o publica na plataforma, permitindo assim que o produto seja buscado e comprado por usuários <br/><br/> 10. Sistema mostra uma mensagem para o Tutor informando-o que seu produto foi publicado com sucesso <br/><br/> 11. Sistema redireciona o tutor para sua página de produtos postados |  



***


## `Fluxo Alternativo`
### Fluxo Alternativo - Passo 2 - Nome já registrado
| Ações do Ator | Ações do Sistema |
| -- | -- |
|  | 2. Sistema informa que já existe este nome de produto cadastrado <br/><br/> 3. Sistema pede para que o Tutor digite um novo nome para o produto <br/><br/> 4. Sistema volta para o passo 1 |

### Fluxo Alternativo - Passo 5 - Formato de arquivo inválido
| Ações do Ator | Ações do Sistema |
| -- | -- |
|  | 5. Sistema informa que o formato do arquivo enviado não é válido <br/><br/> 3. Sistema pede para que o Tutor envie arquivos no formato .mp4 <br/><br/> 4. Sistema volta para o passo 4 |

### Fluxo Alternativo - Passo 9 - Tutor não aceitou os termos de compromisso
| Ações do Ator | Ações do Sistema |
| -- | -- |
|  | 9. Sistema informa que para vender aulas na plataforma é necessário que aceite os termos de serviço <br/><br/> 10. Sistema impede o Tutor de prosseguir e volta para a página de produtos postados do Tutor <br/><br/> |