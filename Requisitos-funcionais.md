## 1\. Gerenciamento de livros — CRUD

- [ ] **RF01 — Cadastrar livros:** Permitir cadastrar livros com título, autor, ISBN (respeitando a regex de validação do ISBN), editora, ano de publicação, categoria, quantidade de exemplares e descrição opcional.
- [ ] **RF02 — Consultar livros:** Permitir pesquisar livros por título, autor, ISBN (respeitando a regex de validação do ISBN) ou categoria, exibindo os dados e a disponibilidade dos exemplares.
- [ ] **RF03 — Editar livros:** Permitir atualizar os dados dos livros cadastrados, validando os campos obrigatórios e preservando o histórico de empréstimos. As alterações nos dados de um livro devem ser refletidas nos empréstimos associados a ele.
- [ ] **RF04 — Remover ou inativar livros:** Permitir remover ou inativar livros, impedindo novos empréstimos sem excluir os registros históricos existentes.
- [ ] **RF19 — Livros arquivados com empréstimos vigentes:** Ao arquivar um livro, os empréstimos em andamento não são alterados: seguem o fluxo normal (renovação, devolução e atraso) e podem ser devolvidos normalmente. O arquivamento bloqueia apenas novos empréstimos e retira o livro do catálogo, preservando o histórico. O bibliotecário deve ser informado, antes de confirmar o arquivamento, de quantos empréstimos ainda estão ativos para aquele livro.

## 2\. Gerenciamento de leitores

- [ ] **RF05 — Cadastrar leitores:** Permitir cadastrar leitores com nome completo, matrícula ou identificador, dados de contato, data de cadastro e status. O diagrama de classes deverá contemplar as propriedades necessárias, incluindo o status que indica se o leitor está apto ou impedido de realizar empréstimos.
- [ ] **RF06 — Consultar leitores:** Permitir pesquisar leitores por nome ou matrícula, exibindo seus dados cadastrais, status e situação dos empréstimos.
- [ ] **RF07 — Editar leitores:** Permitir atualizar os dados pessoais e acadêmicos dos leitores, mantendo a integridade dos registros e tratando atualizações simultâneas para evitar conflitos ou sobrescritas indevidas.
- [ ] **RF08 — Inativar leitores:** Permitir inativar leitores que não estejam mais aptos a realizar empréstimos, impedindo novos empréstimos e preservando o histórico de movimentações. Essa função everá ser realizada por um cron job diário. Também deverá existir um mecanismo agendado para normalizar a situação do leitor após os 10 dias de impedimento, desde que não existam outras penalidades vigentes.

## 3\. Gerenciamento de empréstimos

- [ ] **RF09 — Registrar empréstimo:** Permitir registrar empréstimos vinculando o leitor, o livro ou exemplar, a data do empréstimo e a data prevista para devolução, com prazo padrão de 25 dias.
- [ ] **RF10 — Consultar empréstimos:** Permitir consultar empréstimos ativos, devolvidos e atrasados, exibindo as datas relevantes e a identificação do leitor e do livro.
- [ ] **RF11 — Renovar empréstimo:** Permitir renovar o prazo de um empréstimo por mais 25 dias, desde que sejam atendidos os critérios de elegibilidade definidos no diagrama BPM.
- [ ] **RF12 — Identificar atrasos:** Identificar automaticamente os empréstimos cuja data prevista de devolução tenha sido ultrapassada e cuja devolução ainda não tenha sido registrada. Essa verificação deverá ser realizada por um cron job agendado.
- [ ] **RF13 — Registrar devolução:** Permitir registrar a devolução de um livro, atualizar sua disponibilidade e verificar a existência de atraso para aplicar a penalidade correspondente, quando necessário.
- [ ] **RF14 — Consultar disponibilidade:** Exibir se um livro está disponível, emprestado ou indisponível, considerando a situação e a quantidade de exemplares cadastrados.
- [ ] **RF15 — Validar empréstimos:** Impedir empréstimos quando o leitor estiver inativo, possuir penalidade vigente ou não houver exemplar disponível.
- [ ] **RF16 — Aplicar penalidade por atraso:** Aplicar 10 dias de impedimento por livro devolvido com atraso, acumulando 20 dias para dois livros, 30 dias para três e assim sucessivamente. O sistema deverá registrar o período de impedimento e impedir novos empréstimos durante sua vigência.
- [ ] **RF17 — Não será possível um empréstimo ter 2 ou mais livros ao mesmo tempo.
- [ ] **RF18 — Será possível filtrar por ids, como a Stripe faz. Um empréstimo tem um id no banco, porém também um id user friendly, por exemplo, emp_04394934 ou se pesquisar por id do livro liv_329323 deve aparecer os empréstimos daquele livro. Ou seja guardar isso no banco e o front conseguir filtrar.