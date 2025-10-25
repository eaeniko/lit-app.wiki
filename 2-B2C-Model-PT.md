# 2. Modelo B2C (Pessoal) - O Seletor de Perfis

A experiência B2C é gerenciada por um **Seletor de Perfis** (inspirado em uma tela de seleção de personagem). O usuário pode ter múltiplos perfis locais e um perfil online.

## Plano 1: `Perfil Offline` (O "Plano Grátis")
* **Preço:** R$ 0,00 (e 100% livre de anúncios).
* **Tecnologia:** 100% Local (`Hive`). O app é instantâneo e funciona totalmente offline.
* **Recursos:**
    * Lista de tarefas completa.
    * Acesso a todos os Mini-Games (jogados localmente).
    * Sistema de Conquistas/Maestria local.
    * Inventário e cosméticos locais.
* **Limitação:** É um jogo single-player. Sem amigos, sem rankings, sem backup.

## Plano 2: `Perfil Online - Social` (O "Plano MMO")
* **Preço:** R$ 9,90/mês (ou similar).
* **Tecnologia:** Desbloqueia o Back-end (Servidor Privado).
* **Recursos (Serviço + Comunidade):**
    * **Backup & Sincronia:** Progresso salvo na nuvem e sincronizado (Android, iOS, Steam, Web).
    * **Histórico Ilimitado** de tarefas.
    * **Social:** Lista de Amigos, Chat, Guildas Pessoais.
    * **Competição:** Leaderboards Globais, Guild vs. Guild (GvG).
    * **Economia:** Acesso ao "Passe de Batalha Sazonal" e ao "Mercado" (comércio P2P).
* **Monetização Extra:** Habilita a compra de "Gemas" (moeda paga).

## Plano 3: `Perfil Online - Premium` (O "Pacote Completo")
* **Preço:** R$ 19,90/mês (ou similar).
* **Recursos:**
    * Tudo do Plano `Social`.
    * **+ O Passe de Batalha Premium** incluído automaticamente.
    * **+ Um "Estipêndio" Mensal** de "Gemas" (moeda paga).

## Feature Chave: `Modo Foco (Modo Zen)`
Para atrair usuários de apps minimalistas (como Todoist), o app terá um "Modo Foco":
* **O que faz:** Quando ativado, **esconde** todos os elementos de "jogo" da UI (XP, Níveis, Gacha, Mini-games).
* **O que mantém:** A UI limpa de tarefas, o Avatar (como foto de perfil) e o mini-game "Cozy Room" (como um jardim zen).
* **O Upsell:** Para esse usuário, o apelo do upgrade não é o "jogo", mas a **utilidade** (Backup na Nuvem, Sincronia Multi-plataforma).
