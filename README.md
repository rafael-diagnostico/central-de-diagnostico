# 🛡️ Central de Diagnóstico do Windows

**Verifique a saúde do seu Windows com um clique — e entenda o resultado em linguagem simples.**

A Central de Diagnóstico roda as verificações oficiais de manutenção do próprio Windows e traduz tudo para você: nada de códigos e telas complicadas. No final, ela diz com todas as letras se está tudo bem, se algo foi corrigido ou se o computador precisa de atenção.

---

## ✅ O que ela verifica

1. **Saúde da imagem do Windows** — procura danos nos arquivos internos do sistema (DISM).
2. **Reparo da imagem do sistema** — quando encontra dano, ela corrige usando os arquivos oficiais (DISM RestoreHealth).
3. **Arquivos de sistema protegidos** — confere um por um se algum arquivo importante foi alterado ou corrompido (SFC).
4. **Erros no disco** — examina o disco em busca de erros no sistema de arquivos (CHKDSK).
5. **Saúde física dos discos** — mostra cada disco/SSD do computador e se a saúde dele está boa.

## 🏁 O resultado, sem mistério

Ao terminar, você recebe:

- Um **veredito na tela**: 🟢 **"Seu Windows está saudável"** · 🟡 **"Problemas encontrados e corrigidos"** · 🔴 **"Precisa de atenção"**
- • **Não foi possível confirmar tudo** — quando alguma verificação não consegue concluir; nesse caso, o programa não afirma que está tudo bem.
- Um **resumo simples** (resumo-simples.txt), em linguagem do dia a dia;
- O **relatório técnico completo**, para quem quiser os detalhes;
- Aviso se for preciso **reiniciar o computador** para concluir um reparo.

## ⭐ Recursos

- **Ícone próprio** e tela amigável, com a porcentagem do progresso;
- Semáforo por etapa: você vê o que está rodando e o que já passou;
- Escolha no início: **só verificar** ou **verificar e reparar**;
- Aviso sonoro ao concluir e tempo de cada etapa;
- **Atualizações automáticas**: quando sai uma versão nova, o programa avisa, você aceita, e ele baixa e instala sozinho.
-  **Desligar o computador ao terminar** (opção nova, desmarcada por padrão): ao fim completo da verificação, desliga o computador após 60 segundos, com botão **NÃO DESLIGAR** para cancelar.

## ⬇️ Como instalar

1. Vá à página de [**Releases**](../../releases) deste repositório;
2. Baixe o instalador da versão mais recente (arquivo `.exe`);
3. Abra o instalador e siga os passos — ele pede permissão de administrador, porque as verificações do Windows exigem isso;
4. Depois de instalado, abra a **Central de Diagnóstico** pelo ícone na área de trabalho.

> **Nota:** como o programa ainda não tem assinatura digital, o Windows pode mostrar um aviso azul do SmartScreen na primeira abertura. Clique em **"Mais informações"** → **"Executar assim mesmo"**.

## 💻 Requisitos

- Windows 10 ou Windows 11;
- Conta com permissão de administrador (o próprio programa solicita a elevação);
- Conexão com a internet apenas para baixar atualizações e para a etapa de reparo da imagem do sistema.

## 🔒 Privacidade

A Central de Diagnóstico **não coleta nem envia nenhum dado seu**. Todas as verificações rodam no seu próprio computador, usando apenas as ferramentas oficiais do Windows. O programa faz duas comunicações possíveis: confere neste repositório do GitHub se existe uma versão nova e, durante um reparo, o próprio Windows pode contatar os servidores da Microsoft (Windows Update) para buscar arquivos de reparo. Fora isso, ele não envia seus dados para ninguém.

## 🔄 Atualizações

Quando sai uma versão nova, o próprio programa avisa e — somente se você aceitar — baixa e instala a atualização sozinho. Antes de instalar, ele confere a assinatura digital do projeto e o código SHA-256 da versão nova: atualização adulterada, antiga ou repetida é recusada automaticamente. Antes de atualizar, a versão atual é guardada; se algo der errado na instalação, o programa volta para ela sozinho.

Observação: a assinatura usada nas atualizações é a do próprio projeto. Ela não é o certificado Authenticode do Windows, por isso o SmartScreen pode mostrar "editor desconhecido" ao instalar manualmente — confira sempre o SHA-256 publicado junto da versão.

---

*Ferramenta gratuita de manutenção, feita para qualquer pessoa conseguir cuidar do próprio Windows sem precisar ser técnico.*
