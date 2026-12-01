# Proposta do Projeto

{% hint style="info" %}
Versão pública, atualizada em 30/11/2026. A proposta nasceu como um bloqueador de apostas e foi reescrita em 30/09/2026 (o tema original ficou obsoleto com a proibição federal das apostas online). Hoje o produto se chama **Guardian** e é um **controle parental universal**: vale para qualquer aplicativo do celular, não apenas para jogos.
{% endhint %}

## 1. Nome do projeto

**Guardian — controle parental universal**

**Frase curta:** aplicativo que transforma o tempo de tela em um combinado da família: o responsável define limites e rotinas para qualquer aplicativo do celular do filho, e a criança acompanha quanto ainda pode usar e ganha tempo extra cumprindo missões.

## 2. Equipe

Projeto A3 da unidade curricular Exploração Digital e Fundamentos Tecnológicos, desenvolvido por seis estudantes: Alexandre Lott de Alcântara Bizarria, Christian Lorran da Silva Batista, Lucas Pires Franco, Luiz Philipe Alves dos Santos, Rafael Felipe de Paula e Victor Gabriel Dutra de Abreu.

## 3. Problema ou oportunidade identificada

**Problema:** crianças e adolescentes brasileiros passam muito tempo em jogos, redes sociais e vídeos, e os responsáveis têm poucas ferramentas práticas para aplicar limites de forma consistente entre aplicativos e aparelhos diferentes, sem transformar isso em briga.

**Dados que sustentam o problema:**

* Estudo da USP (programa #Tamojunto 2.0, com mais de 7 mil estudantes de escolas públicas de SP e CE) encontrou que **85,85% dos adolescentes brasileiros jogam videogame** e que **28,17% preenchem os critérios de Transtorno do Jogo pela Internet**, proporção maior que a média internacional. ([fonte](https://jornal.usp.br/ciencias/uso-problematico-de-video-games-entre-jovens-do-brasil-e-maior-que-a-media-de-outros-paises/))
* A **Lei 15.211/2025 ("ECA Digital"/"Lei Felca")**, em vigor desde 17/03/2026, passou a exigir das plataformas verificação de idade mais rígida e ferramentas de controle parental. ([fonte](https://www.cnnbrasil.com.br/tecnologia/lei-felca-proibe-lol-e-outros-jogos-para-menores-no-brasil-entenda/))

**Por que ainda existe espaço para este projeto:** o controle exigido pela lei é implementado **por cada plataforma separadamente** (cada jogo, cada rede social, cada loja). Um responsável com um filho que usa vários aplicativos precisaria configurar cada um, se o aplicativo oferecer essa opção. Falta uma ferramenta única, no nível do aparelho, que junte o controle de tempo de todos os aplicativos. É esse o espaço do Guardian.

## 4. Área de aplicação

Educação e saúde (bem-estar infantojuvenil), com relação direta com a proteção de crianças e adolescentes no ambiente digital (ECA Digital). A solução é **complementar** ao controle que cada plataforma já oferece: reúne tudo em um só lugar.

## 5. Público-alvo e usuários

* **Público-alvo:** famílias com crianças e adolescentes (6 a 17 anos) que usam celular Android.
* **Usuário principal:** o pai, a mãe ou o responsável, que define as regras.
* **Usuário secundário:** a criança ou o adolescente, que vê quanto tempo ainda tem e pede tempo extra.

**Acessibilidade:** linguagem simples nos dois lados, sem tom punitivo ou de vigilância, bom contraste e funcionamento em celulares de entrada.

## 6. Descrição da solução

**Antes:** o responsável cria a conta, instala o app no celular do filho e vincula os dois aparelhos lendo um QR. O app do filho envia a lista de aplicativos instalados.

**Durante:** o responsável define, para cada aplicativo, um limite diário ou um bloqueio, e pode criar rotinas (hora de dormir, hora de estudar) e um bloqueio geral do aparelho. Quando o limite chega, uma tela de bloqueio cobre o aplicativo mostrando o que fazer: a criança pode pedir crédito de tempo extra por uma missão combinada.

**Depois:** o responsável acompanha o relatório do dia e da semana, por aplicativo, aprova ou recusa os créditos pedidos e ajusta as regras quando quiser.

## 7. Principais funcionalidades

**Já implementadas e funcionando no Android:**

* Vínculo dos aparelhos por QR gerado no celular do filho (ou código de 8 caracteres);
* Lista dos aplicativos instalados, com o ícone de cada um;
* Limite diário por aplicativo ou bloqueio total, valendo para **qualquer aplicativo**;
* Rotinas com dias da semana e bloqueio geral do aparelho;
* Medição real do tempo de uso e tela de bloqueio, que funcionam sem internet e com o app fechado;
* Créditos benéficos: o filho cumpre uma missão, pede o crédito e o responsável aprova ou recusa;
* Relatório de uso do dia e dos últimos 7 dias;
* PIN que protege o painel do responsável no celular do filho;
* Aviso ao responsável quando o filho tenta burlar o controle (retira permissão, desativa a proteção ou desinstala);
* Atualização dentro do próprio aplicativo.

**Próximas etapas:**

* Versão para iPhone;
* Sugestão de limites por faixa etária e classificação indicativa;
* Relatórios mais detalhados e comparação entre semanas.

## 8. Uso de inteligência artificial e automação

* O aplicativo **não usa IA** em seu funcionamento: as regras são definidas pelo responsável e aplicadas de forma determinística;
* Automação: o aplicativo é compilado e publicado por um fluxo do GitHub Actions, e as regras de segurança do banco têm testes automáticos.

> **Regra de segurança:** o app nunca faz diagnóstico de vício em jogos, TDAH ou qualquer condição de saúde da criança. Mostra apenas dados objetivos de tempo de uso, e a interpretação fica com a família e, se for o caso, com profissionais de saúde.

## 9. Informações utilizadas pela solução

* **Fornecidas pelo responsável:** e-mail e senha da conta, regras, rotinas, missões e o PIN.
* **Geradas pela solução:** nome do aparelho, nomes e ícones dos aplicativos instalados e minutos de uso por aplicativo por dia (dado pessoal da criança).
* **Não são coletados:** conteúdo de conversas, localização, dados de pagamento, dados de saúde ou dados de terceiros.

**Base legal:** consentimento do responsável legal, conforme o **art. 14 da LGPD**. Os dados ficam no Firebase, protegidos por regras de segurança que só permitem acesso ao responsável vinculado e ao aparelho do próprio filho.

## 10. Tecnologias e ferramentas escolhidas

* **Flutter** para o aplicativo (um só código para o responsável e para o filho);
* **Kotlin nativo** no Android para medir o uso e desenhar a tela de bloqueio;
* **Firebase** (Authentication e Firestore) para conta, vínculo e sincronização, com regras testadas em emulador;
* **GitHub** para o código, as versões do aplicativo (APK) e o site, com **GitHub Actions** para compilar e publicar.

Justificativa: ferramentas gratuitas, bem documentadas e suficientes para entregar um aplicativo real, instalável e atualizável dentro do prazo.

## 11. Viabilidade e escopo

**Entregue:** aplicativo Android completo, com as funcionalidades do item 7, distribuído por Release do GitHub, mais site de apresentação e esta documentação.

**Fora do escopo desta etapa:** versão para iPhone, publicação na Google Play (a loja restringe alguns recursos usados pelo app), bloqueio automático por classificação indicativa e detecção avançada de burla (múltiplas contas, máquina virtual etc.).

## 12. Impactos esperados

**Positivos:** uma ferramenta única para todos os aplicativos, sem configurar cada um; dados objetivos para conversar em família sobre o uso de telas, alinhado à recomendação do estudo da USP (pais devem conversar sobre o conteúdo e combinar a duração).

**Negativos e riscos:** pode gerar conflito se usado de forma punitiva, sem diálogo; passa falsa sensação de segurança (não substitui o acompanhamento humano); adolescentes mais velhos podem tentar contornar o bloqueio, o que o app tenta detectar e avisar.

## 13. Aspectos éticos, de privacidade e segurança

* **Ética:** o app apoia a mediação parental, não é vigilância total. Mostra só tempo de uso, nunca conteúdo, e a criança vê de forma transparente o que é monitorado (uma notificação permanente informa que o acompanhamento está ativo).
* **Privacidade (LGPD art. 14 e Lei 15.211/2025):** consentimento do responsável antes de qualquer coleta; sem venda ou compartilhamento com terceiros.
* **Segurança:** regras do Firestore validadas por 53 testes; PIN para o painel do responsável; atualizações verificadas por SHA-256 e aceitas só entre versões assinadas com a mesma chave.

## 14. Forma de utilização da IA durante o projeto

Uma ferramenta de IA generativa (Claude, da Anthropic) apoiou a pesquisa do contexto legal, o planejamento do escopo, a escrita e a revisão do código (Flutter, serviços Android e regras do Firebase), dos testes e da documentação. O conteúdo foi revisado, executado e testado pela equipe, e as decisões de projeto (funcionalidades, vínculo por QR, política de privacidade) foram tomadas pelos integrantes. O log detalhado está no [Registro de Uso de IA](registro-de-uso-de-ia.md).

## 15. Referências consultadas

* BRASIL. _Lei nº 15.211, de 29 de dezembro de 2025_ ("ECA Digital"/"Lei Felca"). [planalto.gov.br](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2025/lei/l15211.htm). Acesso em: 30 set. 2026.
* BRASIL. _Lei nº 13.709/2018 (LGPD)_, art. 14. [lgpd-brasil.info](https://lgpd-brasil.info/capitulo_02/artigo_14). Acesso em: 30 set. 2026.
* CNN BRASIL. _Lei Felca proíbe LoL e outros jogos para menores no Brasil; entenda_, 2026. [cnnbrasil.com.br](https://www.cnnbrasil.com.br/tecnologia/lei-felca-proibe-lol-e-outros-jogos-para-menores-no-brasil-entenda/). Acesso em: 30 set. 2026.
* JORNAL DA USP. _Uso problemático de videogames entre jovens do Brasil é maior que a média de outros países_, 2026. [jornal.usp.br](https://jornal.usp.br/ciencias/uso-problematico-de-video-games-entre-jovens-do-brasil-e-maior-que-a-media-de-outros-paises/). Acesso em: 30 set. 2026.

## 16. Divisão de funções

O grupo dividiu o trabalho em pesquisa, requisitos e privacidade, interface, testes e documentação. As atividades e os responsáveis de cada uma estão em [Plano de trabalho e participação](plano-de-trabalho.md).

## Conclusão

O Guardian saiu de uma proposta de bloqueador de apostas para um aplicativo Android real de controle parental universal: instalável, atualizável pelo próprio app e com regras de segurança testadas. Falta validar a experiência em mais aparelhos e famílias e abrir caminho para novas plataformas.
