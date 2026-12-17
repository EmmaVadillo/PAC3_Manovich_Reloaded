# PAC 3: Manovich Reloaded – Nous casos d'hibridació del programari

* **Autora:** Emma Vadillo Rojo
* **Assignatura:** Cultura Digital (PAC 3) – Universitat Oberta de Catalunya (UOC)
* **Llicència:** [Creative Commons Reconeixement 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.ca)

---

## Introducció: mirar el present amb les ulleres de Manovich

A *El software toma el mando* (2013), Lev Manovich planteja que el programari ha deixat de ser una eina invisible per convertir-se en el motor universal de la cultura contemporània. En aquesta transició, els documents fixos i tancats del segle XX desapareixen per donar pas a **«actes dinàmics del programari»**: experiències construïdes en temps real entre el dispositiu i el servidor, sovint allotjades al núvol en una **«etapa Beta» constant**.

A partir de la noció de l'ordinador com a *metamedio* d'Alan Kay, Manovich distingeix la **hibridació** de la multimèdia tradicional. Mentre que la multimèdia es limita a juxtaposar textos, imatges o vídeos sense alterar-los, la hibridació —i el seu mecanisme central, la **remesclabilitat profunda** (*deep remixability*)— fusiona tècniques, mètodes de treball i llenguatges prèviament incompatibles dins d'un mateix entorn de programari, originant noves «espècies de mitjans». Aquest assaig aplica aquesta mirada a dos casos contemporanis que podrien formar part d'una segona edició del llibre: **Figma** i **iNaturalist**.

---

## Cas 1: Figma – Disseny col·laboratiu i remesclabilitat profunda al navegador

Si Manovich va centrar gran part de la seva anàlisi en eines d'escriptori com *Photoshop*, *Illustrator* o *After Effects*, **Figma** representa el salt definitiu d'aquest ecosistema al núvol i a la col·laboració simultània. En lloc d'operar com una aplicació nativa instal·lada en local, Figma s'executa directament dins del navegador web mitjançant una arquitectura híbrida que combina un nucli en C++ i un motor de renderitzat propi en **WebGL** —que evita les limitacions del DOM tradicional d'HTML per renderitzar corbes, desenfocaments i màscares amb fluïdesa— amb una interfície construïda en TypeScript i React (Wallace, 2021).

Des de la perspectiva de la **hibridació**, Figma no es limita a reunir en un sol llenç eines de dibuix vectorial, maquetació tipogràfica i prototipatge interactiu; fusiona les tècniques pròpies del disseny gràfic amb la lògica de la programació i l'edició multijugador en temps real. Un exemple clar d'aquesta fusió és el sistema de **xarxes vectorials** (*vector networks*), que supera la rigidesa dels traçats clàssics, així com l'ús de **variables i lògica condicional (`if/else`)** dins dels prototips (Figma Help Center, s. d.). D'aquesta manera, el dissenyador pot definir estats, modes visuals i expressions matemàtiques sense sortir de l'entorn visual, esborrant la frontera històrica entre el prototip estàtic i el codi funcional.

A més, Figma materialitza com poques eines el concepte d'**«acte dinàmic del programari»** i d'**«etapa Beta» permanent**. Els fitxers de Figma no són documents tancats que s'envien per correu electrònic en versions successives, sinó enllaços vius sincronitzats mitjançant WebSockets i un model de dades inspirat en els CRDTs (*Conflict-free Replicated Data Types*), amb una infraestructura al núvol reescrita en Rust per garantir l'estabilitat simultània (Wallace, 2019; Runtime, 2024). Qualsevol canvi realitzat per un usuari s'executa i es propaga a l'instant a la resta de participants, convertint el procés creatiu en un espai social compartit, proper al funcionament descentralitzat de repositoris com GitHub.

* 🔗 🖼️ **Recursos oficials:**
* [How Figma's multiplayer technology works (Figma Blog)](https://www.figma.com/blog/how-figmas-multiplayer-technology-works/)

<img width="800" height="496" alt="Animació multijugador de Figma" src="https://github.com/user-attachments/assets/b06d1b80-6126-4281-ae75-8ab429392016" />

*Animació que mostra com Figma evita el «parpelleig» (flickering) durant un conflicte d'edició simultània entre dos clients. Font: Evan Wallace, [Figma Blog](https://www.figma.com/blog/how-figmas-multiplayer-technology-works/).*

<img width="960" height="761" alt="Disseny d'interfície a Figma" src="https://github.com/user-attachments/assets/51220428-86b0-4e4d-8b8b-c3ba38bcc778" />

*Exemple de prototip d'interfície creat amb Figma per a la Fundació Wikimedia. Font: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Newcomer_Homepage_design.png) (CC0 1.0).*

<img width="1905" height="989" alt="Captura pròpia de l'editor de Figma" src="https://github.com/user-attachments/assets/12e9a955-3b4e-4660-96eb-20c830c6f3f8" />

*Captura pròpia de l'editor web de Figma (plantilla Variables Playground) on s'aprecien el panell de capes, el llenç amb paràmetres tipogràfics dinàmics i la pestanya de prototipatge.*

---

## Cas 2: iNaturalist – Ciència ciutadana, visió per computador i *crowdsourcing* multimodal

Per il·lustrar la hibridació a gran escala, Manovich va recórrer a *Google Earth* com a exemple de «nova espècie de mitjà» capaç de combinar cartografia, sistemes GIS, fotografia i programari social. Avui, **iNaturalist** —una iniciativa conjunta de la California Academy of Sciences i la National Geographic Society— duu aquesta lògica al terreny de la biodiversitat i la ciència ciutadana, reunint prop de 300 milions d'observacions i 5 milions d'usuaris registrats arreu del món (Wikipedia, 2026).

La plataforma exemplifica una **remesclabilitat profunda** entre tècniques tecnològiques i pràctiques socials molt diverses. En una sola observació convergeixen la **fotografia mòbil**, la captura automàtica de **metadades espaciotemporals** (geolocalització i data), una xarxa social temàtica, un sistema de **visió per computador** i bases de dades científiques obertes (Callaghan et al., 2022). Quan una persona puja una fotografia d'un organisme, el programari combina la semblança visual amb les coordenades geogràfiques per suggerir identificacions taxonòmiques mitjançant models d'intel·ligència artificial entrenats precisament amb les dades aportades per la mateixa comunitat (Nesta, 2019) —un conjunt obert que inclou centenars de milers d'imatges etiquetades de milers d'espècies (Google Research, 2018).

Tanmateix, la hibridació d'iNaturalist no es queda en l'automatització algorítmica: el seu nucli és la validació humana col·lectiva. Perquè una observació obtingui el segell de **«Research Grade»** (grau de recerca) i s'integri automàticament a repositoris científics internacionals com la *Global Biodiversity Information Facility* (GBIF), cal que rebi almenys dues identificacions de la comunitat i un consens superior a dos terços a nivell d'espècie (Callaghan et al., 2022; Wikipedia, 2026). Aquesta combinació d'algoritmes i saviesa col·lectiva ha multiplicat per deu l'ús de dades d'iNaturalist en articles científics revisats per parells en cinc anys, abastant 128 països (Grattarola et al., 2025).

* 🔗 🖼️ **Recursos oficials:**
* [Plataforma iNaturalist](https://www.inaturalist.org/) | [Estudi de cas a Nesta](https://www.nesta.org.uk/feature/ai-and-collective-intelligence-case-studies/inaturalist/)

<img width="330" height="714" alt="Reconeixement visual per IA a iNaturalist" src="https://github.com/user-attachments/assets/7c950fc2-d230-40d3-b84e-a5541d4ba04f" />

*Sistema de visió per computador d'iNaturalist suggerint possibles espècies a partir d'una fotografia. Font: Sandra Fauconnier, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:INaturalist_-_image_recognition_helping_to_identify_observation_iOS_app.png) (CC BY 4.0).*

<img width="330" height="714" alt="Observació Research Grade a l'app d'iNaturalist" src="https://github.com/user-attachments/assets/88f2c224-1a15-4f2a-9f20-9a0ce0a037da" />

*Observació validada amb el segell «Research Grade» gràcies al consens de la comunitat i la geolocalització integrada. Font: Sandra Fauconnier, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:INaturalist_observation_in_iOS_app.png) (CC BY 4.0).*

<img width="1642" height="759" alt="Captura pròpia de la plataforma web d'iNaturalist" src="https://github.com/user-attachments/assets/00f306d4-ed3c-4cc6-8678-94f26ea91405" />

*Captura pròpia de la interfície web d'[iNaturalist](https://www.inaturalist.org/), on es visualitzen les observacions geolocalitzades i les dades obertes de biodiversitat.*

---

## Reflexió final: programari al núvol, cultura participativa i *prosumidors*

L'anàlisi conjunta de **Figma** i **iNaturalist** permet ampliar el marc teòric de Manovich en dues direccions clau. D'una banda, tots dos casos confirmen que la «softwarització» contemporània ja no es limita a l'ordinador personal aïllat, sinó que s'articula en infraestructures al núvol dissenyades per a l'acció simultània. De l'altra, evidencien el trànsit d'una cultura centrada en el creador individual cap a models de **cultura participativa** i ***crowdsourcing***, on els usuaris actuen com a **prosumidors** que produeixen, etiqueten i revisen continguts en entorns oberts.

Aquesta convergència s'alinea amb els trets que Henry Jenkins atribueix a la cultura participativa —baixes barreres d'expressió, suport per compartir creacions i col·laboració entre perfils experts i novells— i amb la lògica de la programació descentralitzada popularitzada per repositoris com GitHub. No obstant això, una mirada crítica també obliga a assenyalar-ne els límits: tal com adverteixen investigadors de ciència ciutadana, a iNaturalist prop del 92 % dels usuaris només aporten observacions mentre que menys d'un 8 % participen activament en la identificació, fet que genera un coll d'ampolla d'expertesa (Callaghan et al., 2022). Així mateix, la dependència d'infraestructures privatives al núvol —com en el cas de Figma— planteja interrogants sobre la sobirania digital i el control a llarg termini dels nostres actes creatius.

---

## Bibliografia i citació de l'ús d'IA

### Referències bibliogràfiques
* **Callaghan, C. T. et al.** (2022). «The benefits of contributing to the citizen science platform iNaturalist as an identifier». *PLOS Biology*, vol. 20, núm. 11, e3001843. Disponible a: https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.3001843
* **Figma Help Center** (s. d.). «Guide to variables in Figma». *Figma Learn*. Disponible a: https://help.figma.com/hc/en-us/articles/15339657135383-Guide-to-variables-in-Figma
* **Google Research** (2018). «The iNaturalist Species Classification and Detection Dataset». Disponible a: https://research.google/pubs/the-inaturalist-species-classification-and-detection-dataset/
* **Grattarola, F. et al.** (2025). «iNaturalist accelerates biodiversity research». *BioScience*. Disponible a: https://flograttarola.com/publication/bioscience2025/
* **Manovich, L.** (2013). *El software toma el mando*. Barcelona: Editorial UOC.
* **Nesta** (2019). «iNaturalist: Helping citizen scientists accurately identify species with computer vision». *AI and Collective Intelligence: case studies*. Disponible a: https://www.nesta.org.uk/feature/ai-and-collective-intelligence-case-studies/inaturalist/
* **Runtime** (2024). «Inside Figma's multiplayer infrastructure». Disponible a: https://www.runtime.news/inside-figmas-multiplayer-infrastructure/
* **Wallace, E.** (2019). «How Figma’s multiplayer technology works». *Figma Blog*. Disponible a: https://www.figma.com/blog/how-figmas-multiplayer-technology-works/
* **Wallace, E.** (2021). «Figma». *Made by Evan*. Disponible a: https://madebyevan.com/figma/
* **Wikipedia** (2026). «iNaturalist». Disponible a: https://en.wikipedia.org/wiki/INaturalist

### Ús d'eines d'Intel·ligència Artificial
Per al desenvolupament d'aquesta PAC s'ha fet un ús de suport d'eines d'intel·ligència artificial (Gemini Notebook) seguint les directrius de la Biblioteca de la UOC:
* **Funció:** suport en la selecció de casos no repetits respecte al fòrum de l'aula, cerca i síntesi de documentació tècnica i bibliogràfica, i supervisió estructural i estilística del document en Markdown.
* **Referència:** Google (2026). *Gemini Notebook* [eina d'intel·ligència artificial]. Consultat el 17 de desembre de 2026.
