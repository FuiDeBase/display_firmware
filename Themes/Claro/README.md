# Claro

Tema claro, com cara de celular, para a **Neptune 4 Max**, com português do Brasil. Baseado no tema
[Expressive](https://github.com/OpenNeptune3D/display_firmware/pull/10), de Ginobeano.

![Prévia](preview.png)

As telas separadas estão na pasta [preview](preview).

Todos os componentes e ids da tela original 1.2.16 foram mantidos, então o display_connector trata este tema como a
tela da Elegoo (`display_type` = `elegoo`).

## O que muda

- O português entra no lugar do italiano e é o idioma inicial. Se a tela abrir em outro idioma, escolha em Ajustes > Idioma.
- A temperatura do bico fica laranja a partir de 100 °C.
- Ajustes abre uma tela de ventoinhas, com a velocidade de cada uma de 10 em 10%, e Ajustes avançados abre um menu de calibração (PID, Z-offset, parafusos, malha, input
  shaper, diagnóstico e testes).
- Extrusor carrega, descarrega e troca o filamento passo a passo, na temperatura de cada material.

Essas telas novas só funcionam com o display_connector modificado: `display_connector/claro.patch`, feito sobre o commit `beff19f`.
O patch também troca as cores e os textos que ele escreve na tela. Para aplicar, dentro da pasta do display_connector:

```
git checkout beff19f
git apply caminho/para/claro.patch
```

O patch traz um `display.service` e uma regra de permissão novos, que precisam ser instalados com sudo para o Wi-Fi funcionar.

## Gerar o arquivo .tft (Windows)

O arquivo pronto está em `tft/OpenNeptuneUi.tft`. Siga estes passos só se mudar o projeto.

1. Instale o [USART HMI 1.68.2](http://filedown.tjc1688.com/USARTHMI/oldapp/USARTHMIsetup_1.68.2.zip).
2. Para deixar o programa em inglês, extraia `dev-resources/USART_HMI_EN_Patch_v1_68_2.zip` por cima de
   `C:\Program Files (x86)\USART HMI`.
3. Abra uma cópia de `HMI/Claro_Neptune_4_Max.HMI`. A primeira abertura demora, porque o editor converte as imagens.
4. Clique em **Compile**. O painel de saída não pode mostrar erros.
5. Clique em **Debug** e confira algumas telas no simulador.
6. Salve o projeto. O arquivo fica bem menor.
7. Em **File > TFT file output**, exporte e salve como `tft/OpenNeptuneUi.tft` nesta pasta.

## Antes de usar na impressora

- Use o `screen-firmware.sh` deste repositório, que veio do PR 10. Ele mantém a tela no modo da Elegoo e desliga o nome que o
  display_connector escreve sobre o início. O instalador antigo não serve para este tema.
- No `display_connector.cfg`, troque o fundo das miniaturas para branco:

  ```
  [thumbnails]
  background_color = ffffff
  ```

- Para voltar à tela da Elegoo, rode o instalador e escolha a opção 2.

## O que foi testado

- O projeto foi montado com o [HMI-patcher](https://github.com/Choccy-vr/HMI-patcher), aberto no USART HMI 1.68.2 e compilado com
  0 erros e 45 avisos.
- As telas novas foram abertas no simulador, e os botões das ventoinhas e do LED enviaram os códigos que o display_connector espera.
- Os 173 testes do display_connector passam com o patch.
- A primeira versão do tema foi gravada em uma Neptune 4 Max (painel TJC4827X243_011C) e o display_connector conectou sem erros.

Ainda falta testar na impressora: troca de filamento, PID, malha, input shaper e parafusos, o Wi-Fi, uma impressão completa e o
`screen-firmware.sh` com este tema. As ventoinhas extras (fan3, fan4 e fan5) podem não ter nada ligado. A prévia é um desenho feito a
partir dos arquivos do projeto, com valores de exemplo.

Fonte: Roboto. Ícones: [Material Design Icons](https://github.com/Templarian/MaterialDesign) e Material Icons, do Google.
Licença: [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0).
