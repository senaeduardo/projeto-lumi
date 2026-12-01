# Engenharia de Requisitos — Projeto Lumi

**Projeto:** Lumi — API e Plataforma de Leitura Acessível para TDAH e Dislexia  
**Instituição:** IFSP — Campus São Paulo Pirituba (Análise e Desenvolvimento de Sistemas)  
**Equipe:** Eduardo de Sena Lima, Eduardo Sampaio Alves de Santana e Kaua Henrique dos Santos

---

## 1. Requisitos Funcionais (RF)

* **RF01 — Seleção de fonte adaptada para dislexia:** O sistema deve permitir alternar a tipografia do texto entre a fonte padrão e fontes adaptadas para dislexia (como *OpenDyslexic*) durante a leitura.
* **RF02 — Modos de contraste visual:** O sistema deve disponibilizar modos de visualização com alto contraste (como modo padrão, alto contraste claro e alto contraste escuro) para melhorar a legibilidade.
* **RF03 — Régua de foco e destaque de linha:** O sistema deve fornecer uma régua de foco ou destaque visual que acompanhe a linha de leitura para reduzir distrações visuais.
* **RF04 — Ajuste fino de tipografia e espaçamento:** O sistema deve permitir ajustar o tamanho da fonte, o espaçamento entre linhas e o espaçamento entre letras/palavras dentro de limites seguros de layout.
* **RF05 — Catálogo e leitura de livros em domínio público (Web):** A plataforma web aberta deve listar obras comprovadamente em domínio público e permitir abri-las para leitura com os recursos de acessibilidade aplicados.
* **RF06 — Persistência de preferências do usuário:** O sistema deve armazenar no banco de dados as preferências de acessibilidade configuradas pelo usuário e reaplicá-las automaticamente em sessões futuras.
* **RF07 — Integração e consumo da API no Moodle:** O sistema deve disponibilizar uma ferramenta ou plugin no Moodle capaz de enviar o conteúdo e os parâmetros de acessibilidade à API via HTTPS e exibir o texto formatado ao estudante.

---

## 2. Requisitos Não Funcionais (RNF)

* **RNF01 — Usabilidade e acessibilidade:** A interface e os controles de acessibilidade devem ser simples, claros, intuitivos e navegáveis por pessoas com TDAH e Dislexia sem exigir treinamento complexo.
* **RNF02 — Segurança na comunicação:** Toda comunicação entre a plataforma web, a integração no Moodle e a API deve ocorrer obrigatoriamente sobre o protocolo **HTTPS**.
* **RNF03 — Desempenho e responsividade:** As alterações visuais (fonte, contraste, régua de foco) e o carregamento das páginas de leitura devem responder de forma ágil em navegadores desktop e mobile em resoluções comuns.
* **RNF04 — Manutenibilidade e rastreabilidade:** A API, o banco de dados e a documentação devem manter arquitetura modular e histórico versionado no Git.

---

## 3. Priorização (MoSCoW) e Critérios de Aceitação

| Código / Item | Prioridade MoSCoW | Critério de Aceitação |
| :--- | :--- | :--- |
| **RF01, RF02, RF03** (Fonte adaptada, contraste e régua de foco) | **Must Have** | **Dado** que o usuário está lendo um texto, **quando** ativa a fonte adaptada, o modo de alto contraste ou a régua de foco, **então** o texto e a interface refletem a alteração imediatamente sem perda do conteúdo ou do trecho lido. |
| **RF05** (Catálogo e leitura de domínio público na Web) | **Must Have** | **Dado** que o usuário seleciona uma obra de domínio público no catálogo web, **quando** abre o leitor, **então** a API busca o texto no banco de dados, aplica a formatação e exibe a obra completa. |
| **RF06** (Salvar e recuperar preferências no banco) | **Should Have** | **Dado** que o usuário altera e salva suas configurações de leitura, **quando** retorna em uma nova sessão, **então** suas preferências anteriores são carregadas e aplicadas automaticamente. |
| **RF07** (Integração/plugin com o Moodle) | **Should Have** | **Dado** um material acessível pelo plugin/ferramenta no Moodle, **quando** o recurso é acionado via HTTPS, **então** a API retorna o conteúdo formatado dentro do ambiente virtual sem falhas de conexão. |
| **RF04** (Ajustes finos de tamanho e espaçamento) | **Could Have** | **Dado** que o usuário ajusta tamanho de fonte ou espaçamento dentro dos limites permitidos, **quando** aplica a mudança, **então** o layout se adapta sem sobreposição ou quebra severa do texto. |
| **Apps nativos iOS/Android e outros LMS** | **Won't Have** | Itens explicitamente fora do escopo desta versão do projeto (conforme RN02). |
