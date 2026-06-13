# Desenvolvimento
O projeto foi desenvolvido utilizando a engine Unity e a linguagem C#.

Durante o desenvolvimento foram criados sistemas responsáveis pela geração de objetos, perseguição de inimigos, detecção do jogador, ataques mágicos e reinício da fase quando o jogador é atingido.

O sistema de geração cria objetos em posições aleatórias do cenário utilizando Coroutines. Os inimigos utilizam scripts de perseguição para seguir o jogador quando ele está dentro da área de jogo.

Para a detecção do jogador foram utilizados Raycasts e CapsuleCasts, permitindo que inimigos e armadilhas identifiquem quando o jogador está em seu campo de visão.

O sistema de combate foi desenvolvido através de ataques mágicos que utilizam Raycast para verificar colisões e causar dano aos inimigos. Além disso, um Line Renderer é utilizado para representar visualmente o disparo mágico.

Todo o cenário foi organizado utilizando objetos tridimensionais simples, permitindo focar nos sistemas de gameplay e interação.