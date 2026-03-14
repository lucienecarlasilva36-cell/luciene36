# luciene36
🏗️ Arquitetura do Componente
O sistema foi dividido em responsabilidades claras para facilitar a manutenção (Lei de Lehman):

Interface Receptora (Consumo): O componente que solicita dados ao Web Service ViaCEP.

Lógica de Negócio (Motor de Cálculo): Onde validamos o estado (PE) e a cidade (Jaboatão).

Interface Provedora (Entrega): O que o sistema retorna para o usuário final.
📈 Qualidade e Metas (Para o seu README.md)
Para garantir a nota máxima no critério de Qualidade, incluam estes pontos no repositório:

Refatoração: O código utiliza o método get() em dicionários para evitar quebras caso a API mude (segurança defensiva).

Confiabilidade: Adicionada verificação de erro para CEPs inexistentes e tratamento de exceções de rede.

Manutenibilidade: Se amanhã a empresa decidir entregar na Paraíba (PB), basta alterar uma linha na lógica de negócio, sem quebrar o consumo da API.

🛠️ Sugestão para o Kanban (GitHub Projects)
Para manter o WIP (Work In Progress) em 2, organizem os cartões assim no seu Board:

Todo: Criar estrutura do repositório; Implementar lógica de frete grátis; Criar tratamento de erro para CEPs de fora de PE.

In Progress: Consumo da API ViaCEP; Formatação da saída do usuário.

Testing/QA: Validar CEP de Jaboatão; Validar CEP de São Paulo (deve ser negado).

Done: Configuração inicial do projeto.
