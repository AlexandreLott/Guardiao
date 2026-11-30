# Guardian

**Controle parental universal para Android.** O responsável define limites e rotinas para qualquer aplicativo do celular do filho; a criança acompanha quanto ainda pode usar e ganha tempo extra cumprindo missões combinadas. *Menos briga. Mais combinado.*

[Baixar o aplicativo (APK)](https://github.com/AlexandreLott/Guardiao/releases/latest) · [Site do projeto](https://alexandrelott.github.io/Guardiao/) · [Documentação](https://guardian-app.gitbook.io/guardian-docs/)

## O que o Guardian faz

* **Limites por aplicativo:** tempo diário para cada aplicativo instalado, ou bloqueio total. Vale para qualquer aplicativo, não só para jogos.
* **Rotinas e bloqueio geral:** horários como a hora de dormir ou de estudar, com dias da semana, e bloqueio de todo o aparelho quando o responsável quiser.
* **Créditos benéficos:** o filho cumpre uma missão, pede o crédito e o responsável aprova ou recusa.
* **Relatório de uso:** resumo do dia e da semana, por aplicativo, no painel do responsável, protegido por PIN no celular do filho.
* **Aviso de burla:** o responsável é avisado se o filho retira uma permissão ou tenta desinstalar o aplicativo.
* **Funciona sem internet:** as regras ficam no aparelho do filho, então o bloqueio vale mesmo com o app fechado.
* **Atualização pelo app:** quando sai uma versão nova, o próprio aplicativo avisa e instala.

## Como usar

1. Baixe o `guardiao.apk` da [versão mais recente](https://github.com/AlexandreLott/Guardiao/releases/latest) nos dois celulares Android e instale.
2. No celular do responsável, escolha **Responsável** e crie a conta.
3. No celular do filho, escolha **Filho**, aceite as permissões e mostre o QR.
4. No celular do responsável, toque em **Adicionar aparelho**, leia o QR e defina as regras.

O passo a passo completo está em [Instalar o Guardian](https://guardian-app.gitbook.io/guardian-docs/documentation/instalar-o-guardian).

## Estrutura do repositório

```
apps/guardiao/           aplicativo Flutter (Android)
packages/guardiao_core/  modelos, pareamento, acesso ao Firebase e tema
firebase/                regras de segurança do Firestore e testes das regras
docs/                    arquitetura e configuração do Firebase
documentation/ home/     páginas do site de documentação (GitBook, sincronizado)
```

O README do aplicativo, com testes, compilação e publicação de versões, está em [apps/README.md](apps/README.md). A arquitetura está em [docs/ARQUITETURA.md](docs/ARQUITETURA.md) e a configuração do Firebase em [docs/CONFIGURAR-FIREBASE.md](docs/CONFIGURAR-FIREBASE.md).

## Tecnologias

Flutter e Dart, Kotlin nativo no Android (medição de uso e tela de bloqueio), Firebase Authentication e Cloud Firestore, GitHub Actions para compilar e publicar o APK.

## Projeto acadêmico

O Guardian é o Projeto A3 da unidade curricular Exploração Digital e Fundamentos Tecnológicos. Parte do código e da documentação foi produzida com apoio de ferramentas de IA, e cada uso está registrado no [Registro de Uso de IA](https://guardian-app.gitbook.io/guardian-docs/documentation/registro-de-uso-de-ia).
