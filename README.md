<p align="center">
  <img src="imagens/capa.png" alt="Tinindo: deixa seu PC tinindo" width="100%">
</p>

<p align="center">
  <a href="https://github.com/PedroSIDev/Tinindo/releases/latest/download/Tinindo.msi"><img src="imagens/baixar.png" alt="Baixar o Tinindo" width="260"></a>
</p>

<p align="center">
  Grátis, com um Pro opcional, para Windows 10 e 11 de 64 bits. Não pede administrador e não precisa instalar mais nada.<br>
  <a href="https://github.com/PedroSIDev/Tinindo/releases/latest">O que mudou na última versão</a>
</p>

O Tinindo prepara o PC para jogar e limpa o que está parado. Ele fica perto do relógio, percebe sozinho os monitores e a placa de vídeo e só mostra o que serve para o seu PC.

## O que ele faz

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="imagens/jogos.png" alt="Página Jogos, com a lista de jogos e os controles de cor">
      <h3>Arruma tudo quando o jogo abre</h3>
      <p>Você escolhe os jogos. Quando um deles abre, o Tinindo liga o desempenho máximo e fecha os programas que você marcou. Quando o jogo fecha, tudo volta ao normal. Ali você também regula as cores do PC inteiro: vibração, brilho, contraste e gama.</p>
    </td>
    <td width="50%" valign="top">
      <img src="imagens/limpeza.png" alt="Página Limpeza, com o espaço e a saúde dos discos">
      <h3>Mostra a saúde do seu disco</h3>
      <p>Temperatura, vida útil, erros e quanto já gravou, com aviso quando o disco está no limite e segura seus downloads. Na mesma página você limpa temporários, caches e arquivos esquecidos, e ele só apaga o que você marcar.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="imagens/desempenho.png" alt="Página Desempenho, com o uso do PC e o check-up">
      <h3>Acha o que segura seu PC</h3>
      <p>O check-up vê se o monitor está abaixo dos Hz que aceita, se o cabo está na placa-mãe, se a RAM está lenta e mais, e mostra como resolver. A página também libera RAM sem fechar nada, reúne os ajustes do Windows que ajudam nos jogos e põe perto do relógio os graus da placa de vídeo e o uso da CPU, ou os graus dela em placas-mãe Gigabyte.</p>
    </td>
    <td width="50%" valign="top">
      <img src="imagens/inicio.png" alt="Página Início, com os monitores e os planos de energia">
      <h3>Troca energia e monitor num clique</h3>
      <p>Frio para esquentar menos, Ultra para jogar. E, se você divide um monitor com um console, o PC passa para a outra tela pelo botão, por <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>M</kbd> ou sozinho, quando o monitor permite.</p>
    </td>
  </tr>
</table>

## FPS na tela, grátis

Um mostrador do Tinindo com o FPS e, se você quiser, 1% low, uso e temperatura da placa de vídeo e da CPU, RAM e hora. Ele aparece por cima do jogo ou no outro monitor, e você escolhe o tamanho, a cor, o canto e se tem fundo. Liga em **Jogos > FPS na tela**, e o jogo precisa estar na sua lista e em **Tela cheia em janela**. Se ele estiver em **Tela cheia**, o FPS vai sozinho para o outro monitor.

## Tinindo Pro

Tudo que está acima é grátis e não pede conta. O Pro é opcional, pago uma vez só e vale em 2 PCs:

<p align="center">
  <img src="imagens/avancado.png" alt="Painel avançado do Pro, com o PC desenhado, os números ao vivo, o histórico e as horas de jogo" width="100%">
</p>

- **Cada jogo do seu jeito:** cores, energia e programas para fechar diferentes em cada um.
- **Painel avançado:** uma janela grande com o seu PC desenhado e os números ao vivo de cada peça, com todos os discos. Dali mesmo você libera RAM, fecha programas pesados, troca a energia, limpa o disco ou faz tudo no botão Otimizar.
- **Resumo da partida:** quando o jogo fecha, mostra quanto durou, a temperatura máxima e se faltou RAM, processador ou placa de vídeo.
- **Histórico do PC:** temperatura e uso dos últimos 30 dias, guardados só no seu PC.
- **Limpeza toda semana:** no dia que você escolher, só com o que você marcou.
- **Preferências na conta:** formatou ou trocou de PC, é só entrar e trazer de volta.

Para ter, abra **Ajustes > Conta e Pro**. O preço aparece ali antes de você pagar, e o pagamento é feito no Mercado Pago.

## Como instalar

1. Baixe o **[Tinindo.msi](https://github.com/PedroSIDev/Tinindo/releases/latest/download/Tinindo.msi)** e abra. Se já usa o Tinindo, feche ele antes (botão direito no ícone > **Sair**): assim leva segundos.
2. A janela do instalador fecha sozinha e o Tinindo abre em seguida. O ícone fica perto do relógio, às vezes dentro da setinha `^`.
3. Escolha seus jogos na página **Jogos**. A lista começa vazia.

> **Apareceu um aviso azul?** O Windows pode mostrar isso porque o app não tem assinatura digital paga. Se o seu antivírus acusar alguma coisa, não libere: avise quem te passou o app.

## Perguntas comuns

<details>
<summary><b>Dá ban?</b></summary>
<br>

O Tinindo não abre, lê nem altera o processo do jogo, não injeta nada e não instala driver. As cores são mudadas pelo Windows e pelo driver oficial da NVIDIA.

O FPS é contado pelos avisos que o próprio Windows dá a cada quadro, e o mostrador é uma janela comum do Tinindo por cima da tela. Com FACEIT, Vanguard ou ESEA abertos junto com o jogo, o FPS e a temperatura da CPU param sozinhos. Para não ter nada por cima do jogo, use a opção **Na outra tela**.

Mesmo assim, ele não tem aprovação oficial de nenhum anti-cheat, então ninguém pode garantir. Se algum reclamar, feche o Tinindo antes de jogar. A opção **E depois se fecha**, em Jogos, faz isso sozinha: ele arruma o PC e sai uns 10 segundos depois que o jogo abre.

</details>

<details>
<summary><b>Como ele lê a temperatura da CPU sem driver?</b></summary>
<br>

Muitas placas-mãe Gigabyte já informam a temperatura ao Windows, e o Tinindo pergunta por esse caminho, usando só o que vem no sistema. Como o Windows exige administrador para isso, a leitura fica num serviço pequeno, instalado apenas se você ligar a opção em **Desempenho**. É o mesmo serviço que conta o FPS. Ele só responde esses números, não aceita comandos e fecha sozinho quando ninguém está olhando.

Antes de mostrar os graus, o Tinindo confere se o sensor esquenta quando a CPU trabalha. Em outras placas-mãe, ele continua mostrando o uso em %.

</details>

<details>
<summary><b>Como ele se atualiza?</b></summary>
<br>

De hora em hora, fora de jogo, ele confere aqui se saiu versão nova e avisa no painel. Nada é instalado sem o seu clique, e ele recusa arquivos que não tenham a assinatura do projeto. Dá para desligar em Ajustes.

Quem usava o app com o nome antigo, Sherex, atualiza pelo mesmo botão e mantém as escolhas.

</details>

<details>
<summary><b>Funciona sem placa NVIDIA ou com um monitor só?</b></summary>
<br>

Funciona. Brilho, contraste, gama, limpeza, RAM e energia servem para qualquer PC. Só a vibração das cores e a troca automática para o console precisam de NVIDIA, e a troca de tela precisa de dois monitores.

</details>

<details>
<summary><b>Por que meu disco mostra menos informações?</b></summary>
<br>

O Windows só libera todos os números sem administrador nos SSDs NVMe. Em HDs e SSDs SATA aparecem o uso ao vivo e, quando o disco informa, a temperatura e o aviso de falha.

</details>

<details>
<summary><b>O que fica guardado se eu criar uma conta?</b></summary>
<br>

O e-mail, o nome dos seus PCs e se você tem o Pro. Quem compra tem o e-mail enviado ao Mercado Pago, e o Tinindo nunca vê seu cartão nem seu banco. Se você ligar a opção de guardar as preferências, vão junto suas escolhas, os jogos da lista e as pastas dos programas marcados para fechar.

Dá para apagar a conta em **Ajustes > Conta e Pro > Sair ou apagar a conta**. Se você comprou, sobra só o registro da compra, sem seu e-mail. Quem não cria conta não envia nada disso.

</details>

<details>
<summary><b>Como tirar do PC?</b></summary>
<br>

Desligue **Abrir com o Windows** em Ajustes, feche o Tinindo pelo botão direito no ícone e desinstale em **Configurações do Windows > Aplicativos**.

</details>

---

<sub>Os prints usam dados de exemplo.</sub>
