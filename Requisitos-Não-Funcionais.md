## Conformidade e Privacidade

- [ ] **RNF01 — LGPD:** Garantir a proteção dos dados pessoais de leitores e bibliotecários, conforme a Lei Geral de Proteção de Dados.

## Identidade Visual e Interface (UI)

- [ ] **RNF02 — Identidade visual:** Aplicar a regra 60-30-10 na hierarquia de cores da interface (UI).
- [ ] **RNF06 — UI:** A identidade visual deve ser estilo "clássica", isto é, notadamente artística, fina, que evoca a beleza da literatura.

## Desempenho e Escalabilidade

- [ ] **RNF03 — Desempenho:** Garantir que as principais telas carreguem em até 2 segundos, em condições normais de uso.
- [ ] **RNF13 — Escalabilidade:** O software deve suportar pelo menos 20 transações por segundo ou dezenas/centenas de usuários concorrentes sem degradação do serviço.

## Disponibilidade e Integridade

- [ ] **RNF04 — Disponibilidade:** Manter disponibilidade mensal mínima de 99,5%, desconsiderando períodos de manutenção programada previamente comunicados.
- [ ] **RNF11 — Integridade:** Em caso de queda repentina de energia ou do servidor, o banco de dados não deve corromper transações de empréstimo em andamento.

## Tecnologia

- [ ] **RNF05 — Linguagem do backend:** Será desenvolvida a API da Bibliofy usando a linguagem de programação Python na versão 3.14.

## Autenticação e Segurança

- [ ] **RNF07 — Auth:** Uma vez criado o cadastro, não é preciso logar; o usuário vai direto para a página inicial.
- [ ] **RNF08 — Auth:** O sistema deve implementar autenticação forte e autorização baseada em perfis distintos (Leitor, Bibliotecário).
- [ ] **RNF09 — Auth:** Todas as senhas de usuários e dados sensíveis devem ser armazenadas com criptografia forte (ex.: bcrypt ou SHA-256), e o tráfego deve usar HTTPS/TLS.

## Auditoria

- [ ] **RNF10 — Auditoria:** O sistema deve registrar em log imutável todas as operações críticas, como empréstimos, devoluções manuais e alterações no cadastro de livros.

## Usabilidade

- [ ] **RNF12 — Onboarding:** Um novo bibliotecário deve conseguir realizar um empréstimo ou devolução após no máximo 15 minutos de treinamento intuitivo.