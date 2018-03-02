{{Languages}}
=Ulticampy V2=

==Introdução==

A Ulticampy é uma impressora 3D econômica de construir e muito mais robusta e confiável que os modelos Prusa e Mendel. Além disso, podemos optar fechar ela completamente, reduzindo o ruído e mantendo o calor no interior, ajudando assim a reduzir os custos de impressão e melhorar a qualidade das impressões.

A impressora possui boa estética, graças a suas porcas que ficam alojadas no interior dos painéis, o que lhe dá um aspecto comercial e limpo.

Sua velocidade de impressão é bastante superior a qualquer Prusa e Mendel.

Também existe a opção de montar com uma ou duas cabeças de impressão. O sistema de tracionamento do filamento é do tipo "bowden" que ajuda a reduzir o peso do extrusor e permite utilizar eixos de metal com 6mm. Desta forma, é possível aumentar a velocidade de impressão sem comprometer a qualidade das peças impressas. 

A Ulticampy utiliza um sistema de autonivelamento do eixo Z implementado na ultima versão do Firmware Marlin, o que evita a necessidade de calibração manual do eixo Z.

As buchas de bronze utilizadas para deslizar a cabeça de impressão sobre os eixos X e Y reduzem os custos de manutenção e aumentam a confiabilidade do sistema, comparado aos tradicionais rolamentos lineares.

==Versão 2==

A segunda versão da impressora Ulticampy mantém a essência e desenho da primeira versão. A principal diferença é que a superfície de impressão ficou maior, permitindo a construção de peças maiores: X - 225mm / Y- 235mm / Z-195mm

'''Melhorias em relação a Ulticampy V1'''

*Maior área de impressão
*Re-desenho de 90% das peças impressas
*Re-desenho do carro central, reduzindo seu tamanho
*Interruptor "liga-desliga" da impressora de com um conector C15 de 220v e proteção de sobre-corrente por fusível.
*Conector para USB integrado ao painel traseiro da Impressora para comunicação entre o Arduino e o computador
*Integração do LCD com o painel frontal da impressora (com impressão utilizando cartão de memória)
*Reforço da mesa de impressão para evitar vibrações na mesma (agora possuem 10mm de espessura)
*Agora a fonte de energia, Arduino e Ramps ficam integrados na parte inferior da impressora, escondendo a eletrônica da mesma
*Os buracos dos parafusos agora são escareados, posssibilitando "embutir" os parafusos utilizados na montagem dos paineis.
*A base de impressão é construída aproveitando material que sobra da construção do painel superior, para tornar o material requerido para construção da impressora mais barato.

==Vídeos==
===Vídeo da Montagem===

[https://www.youtube.com/watch?v=2PpcZ0dc1Kw Vídeo da montagem de uma Ulticampy V1. Os mesmos princípios se aplicam a V2.]

===Outros vídeos===
[https://www.youtube.com/watch?v=3n5VCJrKO1w Uma Ulticampy V2 adaptada para impressão com caneta esferográfica]

==Galeria de Fotos==

::<gallery>
Archivo:Ulticampy2_1.JPG
Archivo:Ulticampy2_2.JPG
Archivo:Ulticampy2_3.JPG
Archivo:Ulticampy2_4.JPG
Archivo:Ulticampy2_5.JPG
Archivo:Ulticampy2_6.JPG
Archivo:Ulticampy2_7.JPG
Archivo:Ulticampy2_8.JPG
Archivo:Ulticampy2_9.JPG
Archivo:Ulticampy2_10.JPG
</gallery>

::<gallery>
Archivo:Ulticampy2_11.JPG
Archivo:Ulticampy2_12.JPG
Archivo:Ulticampy2_13.JPG
Archivo:Ulticampy2_14.JPG
Archivo:Ulticampy2_15.JPG
Archivo:Ulticampy2_16.JPG
Archivo:Ulticampy2_17.JPG
Archivo:Ulticampy2_18.JPG
Archivo:Ulticampy2_19.JPG
Archivo:Ulticampy2_20.JPG
Archivo:Ulticampy2_21.JPG
Archivo:Ensamble.png
</gallery>

=Documentos técnicos (em espanhol)=

{| border="0" style="background:#ffffff" align="top" class="sortable wikitable"
! width="80 px" style="background:Lavender; color:Black"|Imagem
! width="100 px" style="background:Lavender; color:Black"|Nome
! width="120 px" style="background:Lavender; color:Black"|Arquivo
! width="800 px" style="background:Lavender; color:Black"|Descrição
|-
|[[Archivo:Pdf-logo.jpg|100px|thumb|left]]||Manual - Projeto completo + Desenho dimensional dos componentes||[http://ulticampy.synology.me/MediaWiki/images/3/3e/Manual.pdf  Descargar]||Manual completo com projeto, relação dos componentes e desenho dimensional de todos os componentes *Agradecimentos ao Dracnas
|-
|[[Archivo:Pdf-logo.jpg|100px|thumb|left]]||Relação de Fornecedores da China e Brasil||[https://www.dropbox.com/s/yypro93eb25wali/kitfull2.ods?dl=0  Download]||Relação completa dos componentes para compra, com link para a loja.
|-
|[[Archivo:Pdf-logo.jpg|100px|thumb|left]]||Relação dos parafusos + desenho dimensional||[http://ulticampy.synology.me/MediaWiki/images/0/01/Tornilleriaulticampy.pdf  Descargar]||Relação completa de parafusos, porcas e arruelas e desenho dimensional dos mesmos *Agradecimentos ao Dracnas
|-
|[[Archivo:Pdf-logo.jpg|100px|thumb|left]]||Cálculo de movimentos e resolução||[http://ulticampy.synology.me/MediaWiki/images/4/4d/CALCULO_DE_LA_RESOLUCI%C3%93N_DEL_MOVIMIENTO.pdf  Descargar]|| Cálculos de resolução e movimento para os drivers A4988 e DRV8825 *Agradecimentos ao Dracnas
|-
|[[Archivo:Obj.png|100px|thumb|left]]||Arquivo OBJ da impressora completa||[http://ulticampy.synology.me/MediaWiki/images/1/1f/Ulticampyobj.rar  Descargar]||Arquivo OBJ com a impressora completa em desenho 3D
|}

=Materiais=
==Estrutura==

{| border="0" style="background:#ffffff" align="top" class="sortable wikitable"
! width="80 px" style="background:Lavender; color:Black"|Imagem
! width="100 px" style="background:Lavender; color:Black"|Nome
! width="120 px" style="background:Lavender; color:Black"|Arquivo
! width="80 px" style="background:Lavender; color:Black"|Quantidade
! width="800 px" style="background:Lavender; color:Black"|Descrição
! width="80 px" style="background:Lavender; color:Black"|Onde Comprar
! width="80 px" style="background:Lavender; color:Black"|Preço
|-
|[[Archivo:Cdrpanel.png|100px|thumb|left]]||Paineis formato CDR||[http://www.ulticampy.synology.me/ulticampy2/paneles/CDR.rar  Descargar]||'''10''' Unidades||Projeto para criação dos painéis com espessura recomendada de 6mm (Base de impressão em 10mm) Formato para Corel Draw Vetorizado *Atualizado 01/02/2015 (Correção das medidas do painel direito + Correção da furação para o conector C14)||Empresas de CNC||R$ 120,00 (MDF) ou R$ 430,00 (Acrílico)
|-
|[[Archivo:Cdrpanel.png|100px|thumb|left]]||Painéis formato DWG||[http://www.ulticampy.synology.me/ulticampy2/paneles/DWG.rar  Descargar]||'''10''' Unidades||Projeto para criação dos painéis com espessura recomendada de 6mm (Base de impressão em 10mm) Formato para Autocad Vetores *Atualizado 01/02/2015 (Correção das medidas do painel direito + Correção da furação para o conector C14)||#||#
|-
|[[Archivo:Sketchuppanel.png|100px|thumb|left]]||Painéis formato SKP||[http://www.ulticampy.synology.me/ulticampy2/paneles/SKP.rar  Descargar]||'''10''' Unidades||Projeto para criação dos painéis com espessura recomendada de 6mm (Base de impressão em 10mm) Formato para Sketchup 3D||#||#
|-
|[[Archivo:Stlpanel.png|100px|thumb|left]]||Painéis formato STL||[http://www.ulticampy.synology.me/ulticampy2/paneles/STL.rar  Descargar]||'''10''' Unidades||Projeto para criação dos painéis com espessura recomendada de 6mm (Base de impressão em 10mm) Formato para programas 3D Formato Genérico 3D||#||#
|}

==Peças Impressas==

{| border="0" style="background:#ffffff" align="top" class="sortable wikitable"
! width="80 px" style="background:Lavender; color:Black"|Imagem
! width="100 px" style="background:Lavender; color:Black"|Nome
! width="120 px" style="background:Lavender; color:Black"|Arquivo
! width="80 px" style="background:Lavender; color:Black"|Quantidade
! width="800 px" style="background:Lavender; color:Black"|Descrição
! width="80 px" style="background:Lavender; color:Black"|Onde Comprar
! width="80 px" style="background:Lavender; color:Black"|Preço
|-
|[[Archivo:Icono-stl.jpg|100px|thumb|left]]||Peças Impressas STL (Revisão 5 6/03/2015)||[http://www.ulticampy.synology.me/ulticampy2/Ulticampy2stl.rar  Download]||'''1''' Kit||Arquivos com todas as peças impressas em STL para impressão (Atualizadas) (Substituidos carros laterais por um modelo Sustituidos carros laterales por un modelo reversível. Agora existe apenas um tipo de tampa reversível. Atualizado para extrusor modelo E3D V6)||Membros da Comunidade RepRap||R$ 120,00
|-
|[[Archivo:Sketchup-logo.jpg|100px|thumb|left]]||Peças Impressas SKP (Revisão 4 17/02/2015)||[http://ulticampy.synology.me/MediaWiki/images/c/c0/Piezas_impresas_SKP.rar  Download]||'''1''' Kit||Arquivo com todas as peças em SKP (Sketchup) + SolidWorks para poder editar as peças do projeto original ||#||#
|-
|[[Archivo:Neoxm3_extruder_mount.jpg|100px|thumb|left]]||Suporte para Motor Extrusor V3 (Autor: NeoxM3)||[http://ulticampy.synology.me/MediaWiki/images/b/b7/Soporte_motor_extrusor.STL  Descargar]
Suporte para Motor Extrusor V3-2||[http://ulticampy.synology.me/MediaWiki/images/e/e3/Soporte_motor_extrusor_v2.STL  Download V2]
||'''1''' ||
Modificações: 
-Base reforçada
-Eliminadas letras e logotipos paa uma impressão mais rápida e consistente
-Buracos deixados de fora porque eles não são usados ​​no nosso modelo
*A versão 2 é a mesma, mas o tubo de teflon guia de 4mm entra mais na peça, para evitar a quebra das "bordas mais delicadas".
||#||#

|-
|[[Archivo:Neoxm3_carroXY_V2.jpg|100px|thumb|left]]||Peças do eixo X-Y sem parafusos (carro central de 6mm) (NeoxM3)||[http://ulticampy.synology.me/MediaWiki/images/2/24/Neoxm3_carroXY_V2_6mm.STL  Download]
Versão para carro central de 8mm||[http://ulticampy.synology.me/MediaWiki/images/8/80/Neoxm3_carroXY_V2_8mm.STL  Download 8mm]
||'''1''' ||
Carro X-Y simétrico, para não usar parafuso. 
Adicionada versão de 8mm para futuro carro central.
||#||#
|-
|[[Archivo:001 botonkill.png|100px|thumb|left]]||001 Botão||||'''1'''|| Botão da caixa do LCD para parada de emergência ||#||#
|-
|[[Archivo:002 carcasalcddel.png|100px|thumb|left]]||002 Carcaça Frontal||||'''1'''|| Carcaça fronta do LCD||#||#
|-
|[[Archivo:003 carcasalcdtras.png|100px|thumb|left]]||003 Carcaça Traseira||||'''1'''||Carcaça traseira do LCD||#||#
|-
|[[Archivo:Centralcarriagee3dv6.png|100px|thumb|left]]||004 Carro Central para E3DV6||||'''1'''|| Carro central adaptado para o extrusor e3d V6||#||#
|-
|[[Archivo:Carro_lateral.png|100px|thumb|left]]||005 Carros Lateral||||'''4'''|| Carros laterais para os eixos X e Y||#||#
|-
|[[Archivo:009_idlermk4.png|100px|thumb|left]]||006 Presilha do tracionador||||'''1'''|| Presilha do tracionador do filamento (utiliza os rolamentos 623zz)||#||#
|-
|[[Archivo:010_Infill_3D_Bowden_Extruder_Direct_Mount_13.5_MK3.png|100px|thumb|left]]||007 Acomplador do tracionador||||'''1'''|| Acoplador do tracionador do filamento||#||#
|-
|[[Archivo:011_RAMPS_Fan_Mount.png|100px|thumb|left]]||008 Suporte do cooler da Ramps||||'''2'''|| Suporte do cooler de 30 mm para resfriar a RAMPS. Montado sobre a placa da RAMPS||#||#
|-
|[[Archivo:012_soportecables.png|100px|thumb|left]]||009 Suporte de Cabos||||'''3'''|| Suporte para possibilitar a organização dos cabos da impressora. Deve ser fixado na impressora com fita dupla face. Os fios são presos utilizando braçadeiras de plástico.||#||#
|-
|[[Archivo:013_soporteendstopX.png|100px|thumb|left]]||010 Suporte EndStop X||||'''1'''|| Suporte para o fim de curso do eixo X||#||#
|-
|[[Archivo:014_soporteendstopY.png|100px|thumb|left]]||011 Suporte EndStop Y||||'''1'''|| Suporte para o fim de curso do eixo Y||#||#
|-
|[[Archivo:015_soporteendstopz_(repaired).png|100px|thumb|left]]||012 Suporte EndStop Z (reparado)||||'''1'''|| Suporte para o fim de curso do eixo Z com acoplador para o motor do servo de autonivelamento||#||#
|-
|[[Archivo:016_soportemotor_(repaired).png|100px|thumb|left]]||013 Suporte Motor X e Y (Reparado)||||'''2'''|| Espaçadores dos motores dos eixos X e Y||#||#
|-
|[[Archivo:017_soporteVarillas_Z.png|100px|thumb|left]]||014 Suporte do Eixo Z||||'''2'''|| Suporte para as guias lineares do eixo Z (12mm)||#||#
|-
|[[Archivo:Tapacarrolateral.png|100px|thumb|left]]||015 Tampas dos Carros Laterais||||'''8'''|| Tampas para os carros laterais (005 Carros Lateral)||#||#
|-
|[[Archivo:022_ventiladorcapa_(repaired).png|100px|thumb|left]]||016 Suporte para ventilador do extrusor (reparado) ||||'''1'''|| Ventilador do extrusor (para filamento PLA) acoplado a peça "004 Carro Central para E3DV6" (reparado)||#||#

|}

==Materiais==

{| border="0" style="background:#ffffff" align="top" class="sortable wikitable"
! width="80 px" style="background:Lavender; color:Black"|Imagem
! width="150 px" style="background:Lavender; color:Black"|Nome
! width="80 px" style="background:Lavender; color:Black"|Quantidade
! width="800 px" style="background:Lavender; color:Black"|Descrição
! width="80 px" style="background:Lavender; color:Black"|Onde Comprar
! width="80 px" style="background:Lavender; color:Black"|Preço
|-
|[[Archivo:F688zz.jpg|100px|thumb|left]]||Rodamiento F688zz||'''8''' Unidades||Rodamientos guía para encastrar en los paneles Diametro Interior 8mm||[http://www.aliexpress.com/item/10Pcs-F688-2Z-F688ZZ-F688zz-F688-zz-F628-8ZZ-Flanged-Flange-Deep-Groove-Ball-Bearings-8/1746945607.html Link] ||USD 7,73 (10 Unidades)
|-
|[[Archivo:623zz.jpg|100px|thumb|left]]||Rodamiento 623zz||'''2''' Unidades||Rodamientos para el empuje de filamento||[http://www.aliexpress.com/item/10pcs-lot-623ZZ-bearing-623-ZZ-3x10x4-Miniature-deep-groove-ball-bearing-623-2Z-ZZ-bearing/32245299639.html Link]||USD 1,64
|-
|[[Archivo:Lm6uu.jpg|100px|thumb|left]]||Rodamiento LM6UU||'''4''' Unidades||Rodamientos para la guía del carro central||[http://www.aliexpress.com/item/4pcs-6mm-LM6UU-LB6UU-6mm-12mm-19mm-6-12-19-precision-Linear-motion-ball-bearing-bush/1771042655.html Link]||USD 3,50
|-
|[[Archivo:LMK12LUU.jpg|100px|thumb|left]]||Rodamiento LMK12LUU||'''2''' Unidades||Rodamientos para la guía de la bandeja de impresión Z||[http://www.aliexpress.com/item/1pcs-Lengthened-Square-Flange-linear-Motion-bearings-LMKL12UU-12mm-Linear-round-shaft-rail-CNC-XYZ/1382920101.html Link]||USD 10,00
|-
|[[Archivo:Casquillos8x11x22.jpg|100px|thumb|left]]||Casquillos de bronce||'''4''' Unidades||Casquillos para el deslizamiento de los carros laterales Las medidas son 8mm Diametro interior, 11mm Diametro exterior, 22mm Largo total||[http://www.aliexpress.com/item/Free-shipping-3d-printer-bushing-4pcs-8mm-11mm-30mm-8-mm-copper-bush-graphite-sleeve-for/2009608067.html Link]||USD 6,50
|-
|[[Archivo:Polea5mm.JPG|100px|thumb|left]]||Polea GT2 5mm||'''2''' Unidades||Polea Gt2 5mm diámetro interior para los motores X e Y||[http://www.aliexpress.com/item/Freeshipping-2pcs-20-teeth-GT2-Pulley-Bore-5mm-2M-GT2-timing-Belt-width-6mm-for-3D/32240661027.html Link]||USD 4,99 (com 2 metros extras de Correia GT2 6mm)
|-
|[[Archivo:Polea8mm.jpg|100px|thumb|left]]||Polea GT2 8mm||'''10''' Unidades||Polea Gt2 8mm diametro interior para el desplazamiento de los ejes cruzados||[http://www.aliexpress.com/item/Wholesale-10pcs-lot-20-teeth-Bore-8mm-GT2-Timing-Pulley-fit-width-6mm-of-2GT-Belt/2038356033.html Link]||USD 8,71
|-
|[[Archivo:Gt2belt.JPG|100px|thumb|left]]||Correa Abierta GT2||'''3''' Metros||Correa de transmisión para los ejes cruzados||[http://www.aliexpress.com/item/Hot-sale-10meter-GT2-6mm-open-timing-belt-width-6mm-GT2-belt/1567081681.html Link]||USD 7,80 (10 Metros)
|-
|[[Archivo:100dientesbelt.jpg|100px|thumb|left]]||Correa Cerrada GT2||'''2''' Unidades||Correa de transmisión para los motores X e Y caracteristicas: 200mm y 100 dientes||[http://www.aliexpress.com/item/10pcs-3d-printer-belt-closed-loop-rubber-GT2-timing-belt-200-2GT-6-teeth-100-length/1944054640.html Link]||USD 4,50 (10 Unidades) 
|-
|[[Archivo:8mm300mm.JPG|80px|thumb|left]]||Husillo 8mm||'''1''' Unidad||Husillo roscado + Tuerca para el eje Z (8mm Diametro 300mm Largo)||[http://www.aliexpress.com/item/3pcs-T8-8mm-screw-300mm-length-2mm-lead-trapezoidal-spindle-screw-with-3pcs-brass-copprt-nut/1831006466.html Link]||USD 10,50 (3 Unidades)
|-
|[[Archivo:Coupler58.jpg|100px|thumb|left]]||Acoplador 5mm - 8mm||'''1''' Unidad||Acoplador para el husillos del eje Z 5mm a 8mm (Acople del husillo con el motor Z)||[http://www.aliexpress.com/item/3pcs-5x8mm-CNC-Motor-Jaw-Shaft-Coupler-5mm-To-8mm-1-5-x-1-3-Flexible/1578228650.html Link]||USD 11,36 (3 Unidades)
|-
|[[Archivo:Mk8.jpg|100px|thumb|left]]||Rueda empuje filamento MK8||'''1''' Unidad||Rueda dentada para el empuje del filamento tipo MK8||[http://www.aliexpress.com/item/MK8-Drive-Gear-for-1-75mm-3mm-Plastic-Filament-3D-Printer-Reprap-Extruder-Stainless-Steel-Wholesale/2047326532.html Link]||USD 17,51 (10 Unidades)
|-
|[[Archivo:4mmneumatic.jpg|100px|thumb|left]]||Acoplador Neumático||'''2''' Unidades||Acoplador neumático de 4mm (Rosca 1/8" Gas)||Lojas de Tubulação Hidráulica||R$ 7,00
|-
|[[Archivo:Ptfetube.jpg|100px|thumb|left]]||Tubo PTFE / Nylon||'''700''' mm||Tubo guia para filamento de 1,75mm Diametro interior 2mm, diametro exterior 4mm||Incluído no Kit do Extrusor(veja abaixo)||R$ -
|}

==Eletrônica==

{| border="0" style="background:#ffffff" align="top" class="sortable wikitable"
! width="80 px" style="background:Lavender; color:Black"|Imagem
! width="150 px" style="background:Lavender; color:Black"|Nome
! width="80 px" style="background:Lavender; color:Black"|Quantidade
! width="800 px" style="background:Lavender; color:Black"|Descrição
! width="80 px" style="background:Lavender; color:Black"|Onde Comprar
! width="80 px" style="background:Lavender; color:Black"|Preço
|-
|No Image||Kit Extrusor E3D V6||'''1''' Unidad||Extrusor E3D V6||[http://www.aliexpress.com/item/E3D-V6-HotEnd-Full-Kit-1-75mm-12V-Bowden-for-RepRap-3D-Printer-Extruder/32306391306.html?spm=2114.10010108.100009.5.vO8446 KIT Extrusor]||USD 26,61
|-
|[[Archivo:Lcd.jpg|100px|thumb|left]]||Controlador LCD 12864||'''1''' Unidad||Controlador LCD + lector de SD (Para hacer la impresora autónoma)||[http://www.aliexpress.com/item/Reprap-Ramps-1-4-Kit-With-Mega-2560-r3-Heatbed-mk2b-12864-LCD-Controller-DRV8825-Mechanical/1956892171.html KIT1]||USD 46,20
|-
|[[Archivo:Endstop.jpg|100px|thumb|left]]||Final de carrera||'''3''' Unidades||Finales de carrera para los ejes X Y Z||Incluso no KIT1
|-
|[[Archivo:Mg90.jpg|100px|thumb|left]]||Servo MG90||'''1''' Unidad||Servo MG90 para la autonivelación del eje Z||Lojas de Hobby/Modelismo||R$ 15,00
|-
|[[Archivo:40mmfan.jpg|100px|thumb|left]]||Ventilador 40mm||'''2''' Unidades||Ventiladores de 40mm, uno para el ventilador de capa y otro para refrigerar la ramps||Loja de Eletronica||R$ 10,00
|-
|[[Archivo:Led30cm.jpg|100px|thumb|left]]||Tiras de led 300mm||'''2''' Unidades||Tiras de led para iluminación de la impresión||[http://www.aliexpress.com/item/1Pcs-Car-Auto-Decorative-Flexible-LED-Strip-12V-30cm-3528-12SMD-High-Power-Waterproof-Car-LED/32521182311.html?spm=2114.01010208.3.119.srAb6u&ws_ab_test=searchweb201556_1,searchweb201644_3_10001_10002_10005_301_10006_10003_10004_9911_62,searchweb201560_5,searchweb1451318400_6149,searchweb1451318411_6448&btsid=0dfaadcd-54a9-4364-837a-b749af248300 Link]||USD 3,82
|-
|[[Archivo:Powersupply.jpg|100px|thumb|left]]||Fuente de alimentación 12V||'''1''' Unidad||Fuente de alimentación para la electrónica||[http://produto.mercadolivre.com.br/MLB-707298563-fonte-chaveada-12v-30a-360w-bivolt-p-cameras-fita-led-cftv-_JM Mercado Livre]||R$95,00
|-
|[[Archivo:Camasili.jpg|100px|thumb|left]]||Cama caliente silicona 250mm X 250mm||'''1''' Unidad||Cama de silicona para poner bajo la mesa de impresión 12V||Incluso no KIT1 (Padrão MK2 - Menor tamanho, porém, compatível com a Ulticampy)
|-
|[[Archivo:Drv8825.jpg|100px|thumb|left]]||Driver Step DRV8825||'''4''' Unidades||Controladores stepper para los motores paso a paso||Incluso no KIT1
|-
|[[Archivo:Mega2560.jpg|100px|thumb|left]]||Arduino Mega 2560||'''1''' Unidad||Arduino Mega 2560 para controlar la impresora||Incluso no KIT1
|-
|[[Archivo:Sku_256129_3.jpg|100px|thumb|left]]||Placa Ramps 1.4||'''1''' Unidad||Placa ramps 1.4 para pinchar en arduino mega||Incluso no KIT1
|-
|[[Archivo:Fuse.jpg|100px|thumb|left]]||Fusible 220v 5A||'''1''' Unidad||Fusible para el conector C14||Lojas de Eletrônica||R$ 2,00
|}

==Guias Lineares==

{| border="0" style="background:#ffffff" align="top" class="sortable wikitable"
! width="80 px" style="background:Lavender; color:Black"|Imagem
! width="150 px" style="background:Lavender; color:Black"|Nome
! width="80 px" style="background:Lavender; color:Black"|Quantidade
! width="800 px" style="background:Lavender; color:Black"|Descrição
! width="800 px" style="background:Lavender; color:Black"|Onde Comprar
! width="800 px" style="background:Lavender; color:Black"|Preço
|-
|[[Archivo:Varillas.jpg|100px|thumb|left]]||Barras para guia linear 8mm||'''2''' Unidades||Guia linear '''8mm''' (Inox, Cromada, Temperada e retificada) '''Medidas: 378mm'''||[http://www.marvitubos.com.br/ Marvitubos]||R$ 143,96 (KIT2)
|-
|[[Archivo:Varillas.jpg|100px|thumb|left]]||Barras para guia linear 8mm||'''2''' Unidades||Guia linear '''8mm''' (Inox, Cromada, Temperada e retificada) '''Medidas: 367mm'''||Ver KIT2
|-
|[[Archivo:Varillas.jpg|100px|thumb|left]]||Barras para guia linear 6mm||'''2''' Unidades||Guia linear '''6mm''' (Inox, Cromada, Temperada e retificada) '''Medidas: 330mm'''||Ver KIT2
|-
|[[Archivo:Varillas.jpg|100px|thumb|left]]||Barras para guia linear 12mm||'''2''' Unidades||Guia linear '''12mm''' (Inox, Cromada, Temperada e retificada) '''Medidas: 345mm'''||Ver KIT2
|}

==Motores==
{| border="0" style="background:#ffffff" align="top" class="sortable wikitable"
! width="80 px" style="background:Lavender; color:Black"|Imagem
! width="150 px" style="background:Lavender; color:Black"|Nome
! width="80 px" style="background:Lavender; color:Black"|Quantidade
! width="800 px" style="background:Lavender; color:Black"|Descrição
! width="80 px" style="background:Lavender; color:Black"|Onde Comprar
! width="80 px" style="background:Lavender; color:Black"|Preço
|-
|[[Archivo:42byghw811.jpg|100px|thumb|left]]||Motor Nema 17 2.5A||'''4''' Unidades||Motor nema 2.5A 42BYGHW811 se recomienda este modelo para los Ejes X, Y, Z y empuje de filamento||[http://www.aliexpress.com/item/HOT-wantai-cnc-router-5-pcs-70oz-in-48mm-2-5-A-4-Lead-Wires-Nema/1455105810.html?spm=2114.01010208.3.105.K92iv4&ws_ab_test=searchweb201556_3,searchweb201644_5_10001_10002_10005_301_10006_10003_10004_62,searchweb201560_1,searchweb1451318400_6151,searchweb1451318411_6452 Link]||USD 69,05
|}

==Cableado==
{| border="0" style="background:#ffffff" align="top" class="sortable wikitable"
! width="80 px" style="background:Lavender; color:Black"|Imagem
! width="150 px" style="background:Lavender; color:Black"|Nome
! width="80 px" style="background:Lavender; color:Black"|Quantidade
! width="800 px" style="background:Lavender; color:Black"|Descrição
! width="80 px" style="background:Lavender; color:Black"|Onde Comprar
! width="80 px" style="background:Lavender; color:Black"|Preço
|-
|[[Archivo:C14.jpg|100px|thumb|left]]||Conector C14 220V||'''1''' Unidad||Conector C14 220v con interruptor integrado, para integrarlo en el panel trasero||[http://www.aliexpress.com/item/NEW-10A-250V-Inlet-Module-Plug-Fuse-Switch-Male-Power-Socket-3-Pin-IEC320-C14/32463018287.html?spm=2114.01010208.3.10.jriVoP&ws_ab_test=searchweb201556_1,searchweb201644_3_10001_10002_10005_301_10006_10003_10004_62,searchweb201560_5,searchweb1451318400_6149,searchweb1451318411_6448&btsid=bc0d99b5-975a-4b71-b0c3-a094e6c0bda8 Link]||USD 1,15
|-
|[[Archivo:Adapter.jpg|100px|thumb|left]]||Alargador Macho-Hembra USB||'''1''' Unidad||Adaptador Alargador USB Macho-Hembra de conexión printer para sacar el conector por la parte trasera de la impresora||AliExpress||USD 2,05
|-
|[[Archivo:Malla.jpg|100px|thumb|left]]||Funda para cables de malla||'''2''' Metros||Malla para agrupar el cableado||Mercado Livre||R$ 40,00 (12 Metros)
|-
|[[Archivo:Ramps2_1.jpg|100px|thumb|left]]||Kit de cables 3D Printer||'''1''' Kit||Kit de cableado para impresoras 3D - 4 X 4 Pines / 3 X 3 Pines / 4 X 2 Pines||[http://www.aliexpress.com/item/1lot-14pcs-complete-wiring-cables-for-3D-Printer-reprap-RAMPS-1-4-Endstops-Thermistors-Motor-freeshipping/1549169507.html Link]||USD 4,24
|}

==Parafusos==
{| class="wikitable"
! Quantidade
! Tipo
! Onde Comprar
! Preço
|-
|16||Arandela Metrica 3mm||Lojas de Parafusos e Ferragens||R$ 80,00 (KIT3 - Em Aço Inox)
|-
|60||Tuerca Metrica 3mm||Ver KIT3
|-
|4||Tuerca Metrica 3mm Autoblocante||Ver KIT3
|-
|3||Tornillos M3 X 12mm||Ver KIT3
|-
|30||Tornillos M3 X 30mm||Ver KIT3
|-
|8||Tornillos M3 X 25mm||Ver KIT3
|-
|12||Tornillos M3 X 18mm||Ver KIT3
|-
|3||Tornillos M3 X 35mm||Ver KIT3
|-
|1||Tornillos M3 X 20mm||Ver KIT3
|-
|35||Tornillos Avellanados M3 X 16mm ||Ver KIT3
|-
|2||Tornillos Avellanados M3 X 12mm ||Ver KIT3
|-
|6||Tornillos Avellanados M3 X 18mm ||Ver KIT3
|-
|2||Muelle 8mm largo||Ver KIT3
|-
|4||Tornillo 4 X 10mm||Ver KIT3
|}

==Frimware==

{| border="0" style="background:#ffffff" align="top" class="sortable wikitable"
! width="80 px" style="background:Lavender; color:Black"|Imagen
! width="100 px" style="background:Lavender; color:Black"|Nombre
! width="120 px" style="background:Lavender; color:Black"|Archivo
! width="800 px" style="background:Lavender; color:Black"|Descripción
|-
|[[Archivo:Download.png|100px|thumb|left]]||Frimware V2||[http://ulticampy.synology.me/MediaWiki/images/4/47/Marlin_Ulticampy_v2.rar  Descargar .RAR]||Frimware Marlin 1.02 configurado con Autolevel mediante servo (Actualizado 06/03/2015)
|-
|[[Archivo:Download.png|100px|thumb|left]]||Frimware V2+ Hysteresis||[http://ulticampy.synology.me/MediaWiki/images/4/40/Ulticampy%2Bhyst.rar  Descargar .RAR]||Frimware Marlin 1.02 configurado con Autolevel mediante servo (Actualizado 18/03/2015 Añadida la función de hysteresis para corregir los circulos)
|}

= Cambios y modificaciones importantes =

* 10/04/2015 - Se libera la fase beta del nuevo sistema de ejes, carro central para doble hot-end, deslizaderas laterales y ventilador de capa para blower
*-06/03/2015 - Se modifican las aceleraciones del frimware marlin 1.0.2 ahora es mas dificil que aparezca banding en las piezas aunque imprimamos deprisa
*-06/03/2015 - Se sustituyen los soportes de las varillas del eje Z, ahora son mas estéticos y algo mas pequeños se rectifican las cotas para el alojamiento de la varillas y el paso de los tornillos m3
*-06/02/2015 - Se sustituyen los soportes de motor X e Y por unos mas ligeros y estéticos con las nuevas cotas se permite que los tornillos m3 deslicen para no tener que roscarlos 
*-03/02/2015 - Se actualiza el frimware a la ultima versión de marlin 1.0.2
*-17/02/2015 - Se modifica el carro central comptatible con e3dv6 para reducirlo en material y redondear las aristas ahora es mas estético y se imprime mas rapido
*-17/02/2015 - Se modifican los carros laterales por una versión reversible para facilitar el montaje

= Beta de nuevos componentes (En fase de desarrollo) =

::<gallery>
Archivo:Ensamblaje.png
Archivo:Enamblaje2.png
Archivo:Ensamblaje2.png
</gallery>

{| border="0" style="background:#ffffff" align="top" class="sortable wikitable"
! width="80 px" style="background:Lavender; color:Black"|Imagen
! width="100 px" style="background:Lavender; color:Black"|Nombre
! width="120 px" style="background:Lavender; color:Black"|Archivo
! width="80 px" style="background:Lavender; color:Black"|Cantidad
! width="800 px" style="background:Lavender; color:Black"|Descripción
|-
|[[Archivo:Icono-rar.png|100px|thumb|left]]||Piezas impresas Beta Nuevo Eje X Y||[http://ulticampy.synology.me/MediaWiki/images/1/13/Betaucv2.rar  Descargar]||'''1''' Kit||Archivo Rar con todas las piezas beta de los nuevos Ejes X e Y + Carrocentral y nuevas deslizaderas laterales
|}
