---
description: Controle parental universal para Android
icon: house
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: false
  outline:
    visible: false
  pagination:
    visible: false
  metadata:
    visible: false
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: false
---

# Guardian

**Menos briga. Mais combinado.** O Guardian é um controle parental universal: o responsável define limites e rotinas para qualquer aplicativo do celular do filho, a criança acompanha quanto ainda pode usar e ganha tempo extra cumprindo missões combinadas.

<a href="https://github.com/AlexandreLott/Guardiao/releases/latest/download/guardiao.apk" class="button primary" data-icon="download">Baixar o app para Android</a> <a href="https://alexandrelott.github.io/Guardiao/" class="button secondary" data-icon="globe">Site do projeto</a> <a href="https://guardian-app.gitbook.io/guardian-docs/documentation" class="button secondary" data-icon="book-open">Diário técnico</a> <a href="https://github.com/AlexandreLott/Guardiao" class="button secondary" data-icon="github">Código no GitHub</a>

&#x20;

<table data-view="cards"><thead><tr><th></th><th></th><th></th></tr></thead><tbody><tr><td><h4><i class="fa-hourglass-half" style="color:$primary;">:hourglass-half:</i></h4></td><td><strong>Limites por app</strong></td><td>Tempo diário para qualquer aplicativo, não só jogos, ou bloqueio total quando fizer sentido. O aplicativo avisa quando o limite chega.</td></tr><tr><td><h4><i class="fa-moon" style="color:$primary;">:moon:</i></h4></td><td><strong>Rotinas e bloqueio geral</strong></td><td>Horários como a hora de dormir ou de estudar, com dias da semana, e bloqueio de todo o aparelho quando o responsável quiser.</td></tr><tr><td><h4><i class="fa-star" style="color:$primary;">:star:</i></h4></td><td><strong>Créditos benéficos</strong></td><td>O filho cumpre uma missão, pede o crédito e o responsável aprova ou recusa. Tempo extra vira recompensa, não briga.</td></tr><tr><td><h4><i class="fa-chart-simple" style="color:$primary;">:chart-simple:</i></h4></td><td><strong>Relatório do uso</strong></td><td>Resumo do uso do dia e da semana, por aplicativo, no painel do responsável. Um PIN protege esse painel no celular do filho.</td></tr></tbody></table>

&#x20;

## O app por dentro

{% columns %}
{% column width="33.33%" %}
<figure><img src="https://alexandrelott.github.io/Guardiao/media/feat-inicio.jpg" alt="Tela inicial do filho, com o tempo restante do dia"><figcaption><p>O filho vê o tempo que ainda pode usar</p></figcaption></figure>
{% endcolumn %}

{% column width="33.33%" %}
<figure><img src="https://alexandrelott.github.io/Guardiao/media/feat-limite.jpg" alt="Limite de tempo de um aplicativo"><figcaption><p>O responsável define o limite de cada app</p></figcaption></figure>
{% endcolumn %}

{% column width="33.33%" %}
<figure><img src="https://alexandrelott.github.io/Guardiao/media/feat-creditos.jpg" alt="Créditos e missões"><figcaption><p>Missões cumpridas viram tempo extra</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

&#x20;

{% columns %}
{% column width="50%" %}
## Como funciona

É um único aplicativo. Na primeira abertura, cada celular escolhe se é do responsável ou do filho.

{% stepper %}
{% step %}
#### Responsável cria a conta

Entra com e-mail e senha e escolhe vincular o aparelho do filho.
{% endstep %}

{% step %}
#### Filho instala e aceita as permissões

O aplicativo mostra um código de vínculo. O responsável o lê e confirma.
{% endstep %}

{% step %}
#### Responsável define as regras

Limites por aplicativo, rotinas, bloqueio geral e missões de crédito.
{% endstep %}

{% step %}
#### Filho acompanha o tempo

Vê o que ainda pode usar, pede créditos e recebe o aviso quando o limite chega.
{% endstep %}
{% endstepper %}
{% endcolumn %}

{% column width="50%" %}
## Por dentro da tecnologia

* **Flutter**: um só código para o app do responsável e o do filho.
* **Firebase**: login do responsável e banco de dados Firestore, protegido por regras de segurança que testamos automaticamente.
* **Kotlin nativo**: mede o tempo de uso e desenha a tela de bloqueio no Android.
* **GitHub**: o código-fonte, as versões do aplicativo (APK) e este site ficam no mesmo repositório.
* **Atualizações pelo app**: quando sai uma versão nova, o próprio aplicativo avisa e instala.

{% hint style="info" icon="book-open" %}
**Quer os detalhes?**

O diário técnico reúne a proposta, a implementação dos aplicativos, o registro de uso de IA e a auditoria do projeto.

<a href="https://guardian-app.gitbook.io/guardian-docs/documentation" class="button primary" data-icon="book-open">Abrir o diário técnico</a>
{% endhint %}
{% endcolumn %}
{% endcolumns %}

&#x20;

## Sobre o projeto

O Guardian é o **Projeto A3** da UC Exploração Digital e Fundamentos Tecnológicos, feito por um grupo de estudantes. A ideia é trocar a imposição por um combinado: o responsável define as regras, o filho enxerga o que vale para ele e tem como ganhar tempo extra.

O aplicativo está em fase de testes e é distribuído fora da Play Store.

{% hint style="warning" icon="robot" %}
**Transparência sobre o uso de IA**

Parte do código e da documentação foi produzida com apoio de ferramentas de IA. Cada uso está registrado na página **Registro de Uso de IA** do diário técnico.
{% endhint %}

&#x20;

<h2 align="center">Conheça, teste e acompanhe</h2>

<p align="center">Baixe o aplicativo, veja o vídeo de apresentação ou acompanhe o desenvolvimento no GitHub.</p>

<table data-card-size="large" data-view="cards"><thead><tr><th></th><th></th><th></th><th></th></tr></thead><tbody><tr><td><h4><i class="fa-mobile-screen">:mobile-screen:</i></h4></td><td><strong>Site do projeto</strong></td><td>Vídeo de apresentação, slides, pitch e o link de download do aplicativo para Android.</td><td><a href="https://alexandrelott.github.io/Guardiao/" class="button secondary">Abrir o site</a></td></tr><tr><td><h4><i class="fa-github">:github:</i></h4></td><td><strong>GitHub</strong></td><td>Código-fonte, versões do aplicativo e histórico de todas as mudanças do projeto.</td><td><a href="https://github.com/AlexandreLott/Guardiao" class="button secondary">Ver o repositório</a></td></tr></tbody></table>
