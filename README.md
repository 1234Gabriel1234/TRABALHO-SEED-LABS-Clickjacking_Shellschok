# README — Clickjacking e Shellshock

**Ambiente Isolado Docker (SEED Ubuntu VM) — Aplicação Elgg / Servidor Shellshock**

## 1. Identificação e instruções de entrega

| | | | |
| :--- | :--- | :--- | :--- |
| **Integrante A:** | Gabriel Henrique Ribeiro de Andrade | **Matrícula A:** | 12611CBS214 |
| **Integrante B:** | Felipe Dario da Silva | **Matrícula B:** | 12611CBS214 |
| **Professor(a):** | Renato Santos Carrijo | **Data:** | 08/12/2026 |
| **Repositório:** | https://github.com/1234Gabriel1234/TRABALHO-SEED-LABS-Clickjacking_Shellschok.git | **Commit:** |  |
| **VM / pacote:** | SEED Ubuntu VM (Docker) | **Navegador/versão:** | Firefox |

## Resumo

Este repositório reúne relatórios e evidências de um estudo prático de **Clickjacking** e **Shellshock** conduzido em ambiente isolado do projeto *SEED Labs* (máquina virtual Ubuntu com contêineres Docker). O trabalho cobre duas frentes:

1. **Clickjacking (UI Redressing)** — demonstração de como uma página externa pode sobrepor elementos invisíveis (`iframes` transparentes) sobre a interface legítima do Elgg, induzindo a vítima a clicar em ações que não deseja executar, como adicionar um amigo ou alterar o perfil. O estudo cobre a construção da página maliciosa, o uso de `opacity`, `position` e `z-index`, e as contramedidas baseadas em cabeçalhos HTTP (`X-Frame-Options` e `Content-Security-Policy: frame-ancestors`).

2. **Shellshock (CVE-2014-6271)** — exploração da vulnerabilidade no Bash que permite execução remota de comandos via variáveis de ambiente manipuladas. O estudo demonstra o ataque contra um servidor CGI vulnerável, a injeção de funções maliciosas no cabeçalho `User-Agent` (ou outros cabeçalhos refletidos em variáveis de ambiente), a execução de comandos no servidor e as contramedidas (atualização do Bash, validação de cabeçalhos e princípio do menor privilégio).

> **Nota de conformidade:** Todos os experimentos foram realizados exclusivamente em ambiente virtualizado e isolado, com contas fictícias pré-configuradas. Nenhuma credencial real ou dado sensível é exposto, e todas as modificações no servidor e no banco de dados foram revertidas ao término dos ensaios. Todos os testes respeitaram o escopo autorizado do laboratório; alvos tecnicamente alcançáveis fora do enunciado não foram testados.

## 2. Visão geral dos relatórios

### 2.1 Clickjacking

O relatório de Clickjacking investiga como uma página controlada por um atacante pode embutir a aplicação legítima em um `iframe` transparente e sobrepor botões ou links falsos, de modo que o clique da vítima atinja a interface real sem que ela perceba.

O estudo demonstra:

* A construção da página maliciosa com `iframe` posicionado, `opacity: 0` e `z-index` elevado;

* A indução de ações autenticadas (como adicionar amigo ou alterar perfil no Elgg);

* A análise das defesas: `X-Frame-Options: DENY` (ou `SAMEORIGIN`) e a diretiva `frame-ancestors` da CSP.

O documento discute por que a proteção deve ser aplicada no servidor da aplicação legítima, e não na página do atacante, e por que a combinação de cabeçalhos é necessária para cobrir navegadores antigos e modernos.

### 2.2 Shellshock (CVE-2014-6271)

O relatório de Shellshock analisa a vulnerabilidade no Bash que permite a execução de comandos arbitrários quando uma variável de ambiente contém uma definição de função maliciosa seguida de comandos. O estudo demonstra o ataque contra um servidor CGI vulnerável, no qual o cabeçalho `User-Agent` (ou outro cabeçalho refletido em variável de ambiente) é manipulado para injetar a carga, e o servidor executa o comando no contexto do processo CGI.

O documento cobre:

* A reprodução via `curl`;

* A verificação do efeito no servidor;

* A análise da causa raiz (versão vulnerável do Bash);

* As contramedidas: atualização do Bash, validação e sanitização de cabeçalhos, uso de variáveis de ambiente com nomes controlados e princípio do menor privilégio para o processo CGI.

### 2.3 Matriz comparativa: Clickjacking × Shellshock

Os dois relatórios são sintetizados em uma matriz comparativa que contrasta Clickjacking e Shellshock quanto a:

* **Vetor de ataque:** Sobreposição de interface no navegador *vs.* injeção em variável de ambiente no servidor;

* **Ativo comprometido:** Ação do usuário autenticado *vs.* execução de comandos no servidor;

* **Defesa primária:** `X-Frame-Options` / `frame-ancestors` *vs.* atualização do Bash;

* **Defesa em profundidade:** CSP, validação de cabeçalhos e menor privilégio;

* **Evidência:** Página maliciosa e clique induzido *vs.* requisição com cabeçalho manipulado e comando executado.

*A matriz está disponível no documento consolidado e serve como referência para comparar causa raiz, impacto e contramedidas das duas classes de falha.*

## 3. Ambiente e escopo

* **Ambiente:** SEED Ubuntu VM com Docker, rede virtualizada isolada.

* **Aplicações:** `www.seed-server.com` (Elgg) para Clickjacking; servidor CGI vulnerável do SEED Labs para Shellshock.

* **Escopo autorizado:** Apenas as aplicações do enunciado, no ambiente isolado. Alvos tecnicamente alcançáveis fora do enunciado não foram testados.

## 4. Referências

* **SEED Labs.** *Clickjacking Attack Lab*; *Shellshock Attack Lab*. Disponível em: <https://seedsecuritylabs.org/>

* **OWASP Foundation.** *Clickjacking Defense Cheat Sheet*; *OS Command Injection Defense Cheat Sheet*.

* **MITRE.** *CVE-2014-6271* (Shellshock).

* **MDN Web Docs.** *X-Frame-Options*; *Content-Security-Policy: frame-ancestors*.
