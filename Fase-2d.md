# Gustavo Rezende e Murilo Rangel
## Link Cena e Vídeo: https://drive.google.com/drive/folders/126jzNmkQ7_zF5hMilYb8GxPeDDM_Wjuj?usp=sharing

### Scripts: 

#### Script para que a câmera siga o jogador de forma suave.
![CameraController](https://github.com/user-attachments/assets/e7b25c3c-567c-4a17-90b0-a4ecd8e5c557)
##### Variáves:
- **target:** Armazena a referência ao jogador.
- **velocity:** É usada internamente pela função **SmoothDamp** para calcular o movimento suave.
- **smoothTime:** Um valor entre 0 e 1 que define o quão rápido a câmera alcança o alvo (menor valor = mais rápido). O atributo **[Range(0,1)]** permite ajustar isso facilmente no Inspetor do Unity.
- **positionOffset:** Permite ajustar a posição da câmera em relação ao jogador através do Inspetor do Unity.

##### Awake():
- Durante a inicialização (**Awake** é chamado antes de **Start**), o script procura um objeto com a tag **"Player"** e salva sua **transform** para que a câmera saiba quem seguir.

##### LateUpdate():
- **LateUpdate():** É chamado depois de todos os **Update()** — ideal para mover a câmera depois que o jogador já se moveu naquele frame.
- **targetPosition:** É a posição do jogador somada ao **positionOffset**, para que a câmera não fique colada nele.
- **SmoothDamp():** Move a câmera suavemente da posição atual até a posição-alvo, de forma desacelerada, usando o **velocity** como referência para manter o movimento suave.

#### Script de movimentação do personagem.
![Movimento](https://github.com/user-attachments/assets/62b0b324-9559-4536-8909-614becc5fef4)
##### Variáves:
- **moveSpeed:** Define a velocidade de movimento. Pode ser ajustada no Inspetor do Unity.
- **rb:** Referência ao componente **Rigidbody2D** do Unity, que controla a física do objeto.
- **moveDirection:** Armazena a direção do movimento com base nos inputs do jogador.

##### Update():
- **Update()** roda a cada frame.
- Aqui, ele está chamando a função que processa as entradas do teclado.

##### FixedUpdate():
- **FixedUpdate()** roda em intervalos fixos, sendo ideal para usar com física (como **Rigidbody2D**).
- Move o personagem de acordo com a direção capturada anteriormente.

##### ProcessInputs():
- **Input.GetAxisRaw("Horizontal")** e **"Vertical"** detectam as teclas padrão de movimentação (A/D, W/S e setas).
- **normalized:** Garante que a velocidade seja constante mesmo ao andar na diagonal (sem ficar mais rápido).

##### Move():
- Calcula a velocidade que o player se movimenta.

#### Script de Interação com os Arquivos.
![Arquivo](https://github.com/user-attachments/assets/d479da2b-5f74-4dca-89a0-0baca97216bf)
##### Variáves:
- **arquivo**: Objeto de UI que representa o conteúdo a ser mostrado.
- **texto:** Elemento de texto que pode ser exibido dentro do **arquivo**.
- **index:** Contador (atualmente não usado, mas vai ser para controlar o conteúdo das páginas de cada arquivo).
- **playerIsClose:** Dita se o jogador está perto do arquivo e pode interagir.

##### Update():
- A cada frame, verifica se:
- A tecla **E** foi pressionada enquanto o jogador está perto do arquivo.

- Se o arquivo já está ativo, ele é fechado.
- Se está inativo, ele é aberto.

##### zeroText():
- Reseta o index para 0.
- Fecha o arquivo (esconde o painel).

##### OnTriggerEnter2D e OnTriggerExit2D:
- Ativa **playerIsClose** quando algo com a tag **"Player"** entra na área de colisão do objeto com este script.
- Desativa **playerIsClose** e fecha o arquivo automaticamente quando algo com a tag **"Player"** sai da área de colisão do objeto.