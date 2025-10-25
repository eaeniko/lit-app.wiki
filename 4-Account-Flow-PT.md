# 4. O Fluxo de Contas (A "Ponte")

A interação entre os perfis é a chave do Superapp:

1.  **Perfil Offline (Grátis):** O usuário começa com um save local (`Hive`). Ele pode ter múltiplos saves locais.
2.  **O Upgrade B2C:** Um usuário `Free` pode pagar pelo `Plano Social`.
    * **Whitelist (Fundadores):** Se ele for um Fundador (Kickstarter, família), o app permite uma **migração única** do save local (`Hive`) para o novo Perfil Online (verificado por e-mail).
    * **Usuário Padrão:** O app cria um **Perfil Online limpo, Nível 1**. O Perfil Offline antigo permanece separado no Seletor de Perfis.
3.  **O Upgrade B2B:**
    * Um usuário `Free (Offline)` é convidado para um `Team Pro`.
    * Para aceitar, ele é **forçado a criar uma Conta Online** (por segurança e anti-cheat).
    * O app migra o save (se estiver na Whitelist) ou cria um Perfil Online Nível 1.
    * A empresa paga pelo acesso ao "Perfil de Equipe" (a parte do Trello).
    * As features do `Plano Social` (Amigos, Mercado, Sincronia com Steam) permanecem **bloqueadas (🔒)**, criando um upsell perfeito do B2B para o B2C.
4.  **Cancelamento (Parar de Pagar):**
    * Se um usuário para de pagar o `Plano Social`, seu **Perfil Online não é deletado**.
    * No "Seletor de Perfis", o `Perfil Online` aparece com um **ícone de cadeado (🔒)**.
    * Clicar nele mostra o perfil "congelado" (um "snapshot" do último dia) com a mensagem: "Reative sua assinatura para continuar de onde parou."
    * O usuário pode, enquanto isso, continuar usando seus `Perfis Offline` normalmente.
