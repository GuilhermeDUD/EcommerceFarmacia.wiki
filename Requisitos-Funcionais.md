# Requisitos Funcionais 1

Identificador: RF1

Classificação: Funcional

Descrição: O sistema deve permitir que o usuário busque medicamentos por nome ou princípio ativo.

Origem: HdU1, RdN6

## Critério de Aceitação – Gherkin

Funcionalidade: Busca de medicamento

Cenário: Buscar medicamento por nome

Dado que o usuário esteja na tela de busca

Quando ele digitar "Dipirona"

E clicar em pesquisar

Então o sistema deve exibir uma lista de medicamentos relacionados

## Por que esse requisito existe?

Porque a funcionalidade central do sistema é conectar o usuário ao medicamento desejado. Sem a busca, o aplicativo não cumpre seu objetivo principal de intermediar a compra.

A busca por princípio ativo é importante para permitir alternativas genéricas e ampliar opções de preço.

# Requisitos Funcionais 2

Identificador: RF2

Classificação: Funcional

Descrição: O sistema deve exibir farmácias próximas com disponibilidade e preço do medicamento.

Origem: HdU1, RdN1, RdN6

## Por que esse requisito existe?

Porque o diferencial do aplicativo é localizar farmácias próximas com estoque real disponível.

Sem essa funcionalidade:

O usuário poderia tentar comprar algo indisponível.

O sistema perderia credibilidade.

A proposta de comparação de preço não existiria.

# Requisitos Funcionais 3

Identificador: RF3

Classificação: Funcional

Descrição: O sistema deve permitir a compra do medicamento pelo aplicativo.

Origem: HdU2, RdN1, RdN2, RdN5

## Por que esse requisito existe?

Porque o aplicativo é um sistema de e-commerce.

Sem o processo de compra:

O sistema seria apenas um catálogo.

Não haveria geração de pedidos.

Não seria possível gerar a agenda automaticamente após pagamento.

Esse requisito conecta o módulo de catálogo ao módulo financeiro.

# Requisitos Funcionais 4

Identificador: RF4

Classificação: Funcional

Descrição: O sistema deve gerar automaticamente uma agenda de administração do medicamento com base na bula.

Origem: HdU3, RdN3, RdN5

## Por que esse requisito existe?

Porque o sistema não apenas vende medicamentos, ele auxilia no tratamento correto.

Esse requisito:

Reduz erros de administração

Aumenta adesão ao tratamento

Diferencia o aplicativo de marketplaces comuns

Ele transforma o sistema em uma ferramenta de acompanhamento de saúde.

# Requisitos Funcionais 5

Identificador: RF5

Classificação: Funcional

Descrição: O sistema deve enviar notificações nos horários programados.

Origem: HdU4

## Por que esse requisito existe?

A agenda sem lembrete não garante ação.

Esse requisito:

Evita esquecimento de doses

Aumenta a eficácia do tratamento

Mantém o usuário engajado no aplicativo

Ele garante que a funcionalidade da agenda realmente produza resultado prático.

# Requisitos Funcionais 6

Identificador: RF6

Classificação: Funcional

Descrição: O sistema deve permitir que o usuário confirme a administração da dose.

Origem: HdU4

## Por que esse requisito existe?

Para permitir controle e histórico do tratamento.

Sem confirmação:

Não há acompanhamento real

O sistema não sabe se o usuário está seguindo corretamente

Não é possível gerar relatórios futuros

Esse requisito dá inteligência ao sistema.