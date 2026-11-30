# Como o aplicativo funciona

O Guardian é **um único aplicativo Flutter**. Na primeira abertura, a pessoa escolhe se o aparelho é do responsável ou do filho, e o app mostra só as telas dessa função. A plataforma oficial é o **Android**, onde o aplicativo roda por completo.

{% hint style="info" %}
**Em uma frase:** o responsável define as regras para qualquer aplicativo do celular do filho; o aparelho do filho mede o tempo de uso, bloqueia quando o limite chega e informa o responsável.
{% endhint %}

## Um app, duas funções

|  | Aparelho do filho | Aparelho do responsável |
| --- | --- | --- |
| Quem usa | A criança ou o adolescente | Pai, mãe ou responsável |
| O que faz | Mostra o QR de vínculo, envia os aplicativos instalados, mede o uso, bloqueia ao passar do limite, mostra o tempo restante e deixa pedir créditos | Cria a conta, lê o QR de cada filho, define limites, rotinas e bloqueio geral, aprova créditos e vê o relatório |

A função fica guardada no aparelho e pode ser trocada pelo menu da conta. Trocar a função encerra a sessão antes, para nunca misturar os dados dos dois lados.

## Como funciona o vínculo

Quem gera o código é o **aparelho do filho**:

1. O app do filho mostra um **QR** e, embaixo, um código de reserva de 8 caracteres. Ele vale 10 minutos, é de uso único e se renova sozinho.
2. No aparelho do responsável, em **Adicionar aparelho**, o app lê o QR com a câmera (ou o responsável digita o código).
3. O app mostra o nome do aparelho para o responsável conferir e só vincula depois do toque em **Vincular**.
4. O aparelho do filho percebe o vínculo e avança sozinho.

Um responsável pode vincular **vários aparelhos de filhos**. Não é preciso domínio nem servidor próprio: o QR carrega só o código, e o vínculo acontece pelo Firebase, protegido por regras de segurança.

## Regras do responsável

* **Limite por aplicativo:** tempo diário para cada aplicativo instalado, ou bloqueio total. Vale para qualquer aplicativo, não só para jogos.
* **Rotinas:** horários (como hora de dormir ou de estudar) com dias da semana.
* **Bloqueio geral:** bloqueia todo o aparelho quando o responsável quiser.
* **Créditos benéficos:** o filho cumpre uma missão combinada, pede o crédito e o responsável aprova ou recusa. Crédito aprovado vira tempo extra.
* **PIN:** protege o painel do responsável no celular do filho.

## Medição e bloqueio (Android)

O tempo de cada aplicativo vem das estatísticas de uso do sistema (o usuário concede uma permissão especial). Um serviço em primeiro plano confere o aplicativo aberto e, quando o limite acaba ou o aplicativo está bloqueado, cobre a tela com a tela de bloqueio e leva o filho para o início. As regras ficam guardadas no próprio aparelho, então **o bloqueio funciona sem internet e com o app fechado**, e volta sozinho depois que o celular reinicia.

## Relatório e sincronização

O aparelho do filho envia os minutos de uso ao Firebase, e o responsável vê o dia e os últimos 7 dias, por aplicativo. A lista de aplicativos é enviada ao abrir o app, ao voltar para ele e a cada 6 horas; só é escrita de novo quando algo muda.

## Aviso de tentativa de burla

O responsável é avisado quando o filho retira uma permissão, desativa a proteção contra desinstalação, quando o serviço de acompanhamento para ou quando o aparelho fica 45 minutos sem sinal (indício de desinstalação). A verificação roda em segundo plano nos dois aparelhos a cada 15 minutos, e o aviso chega com atraso de cerca de 15 a 30 minutos.

## Atualização dentro do aplicativo

Ao abrir e a cada 6 horas, o app consulta a Release mais recente. Se houver versão nova, aparece um aviso com o botão **Atualizar**: o APK é baixado dentro do app, verificado por SHA-256 e entregue ao instalador do Android, que pede a confirmação. A atualização só é aceita entre versões assinadas com a mesma chave.

## Testes

* Núcleo compartilhado e telas do aplicativo: testes automáticos de Flutter, incluindo o fluxo de vínculo, o cálculo de uso e a atualização;
* Regras de segurança do Firestore: 53 testes em emulador do Firebase;
* Aplicativo compilado e instalado em aparelhos Android reais.

## Limites conhecidos

* O responsável só recebe o uso do dia enquanto o aplicativo do filho está aberto; o bloqueio, porém, continua funcionando em segundo plano.
* A desinstalação não pode ser comunicada pelo próprio aparelho: o responsável é avisado quando o administrador do dispositivo é desativado ou quando o aparelho fica sem sinal por 45 minutos. A Google Play restringe o uso do administrador do dispositivo, por isso o app é distribuído por Release do GitHub.
* O código tem uma base para Windows, mas a versão de Windows não é distribuída nem foi validada. A plataforma oficial é o Android.
* Não há versão para iPhone.

## Privacidade

O app guarda o mínimo necessário: o nome do aparelho, os nomes e ícones dos aplicativos instalados, as regras definidas pelo responsável e os minutos de uso por aplicativo por dia. Não coleta conversas, localização nem dados de pagamento, e a criança vê tudo o que é monitorado, com uma notificação permanente informando que o acompanhamento está ativo. A base legal é o consentimento do responsável (LGPD, art. 14).

Veja também: [Proposta do Projeto](proposta-do-projeto.md) e [Instalar o Guardian](instalar-o-guardian.md).
