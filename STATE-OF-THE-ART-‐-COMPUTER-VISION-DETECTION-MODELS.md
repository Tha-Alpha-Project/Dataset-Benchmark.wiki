<html>
<body>
<!--StartFragment--><h1 data-start="179" data-end="267">Estado del Arte en Detección de Objetos para Baloncesto con Visión por Computador 🏀🔍</h1>
<p data-start="269" data-end="628">Este documento resume la investigación actual (2024-2025) en modelos, datasets y frameworks utilizados para la detección de objetos en el contexto del baloncesto, incluyendo jugadores, balón, posiciones y elementos del campo, tanto con cámaras fijas como móviles. Se incluyen enfoques académicos, soluciones open-source, benchmarks y consideraciones técnicas.</p>
<hr data-start="630" data-end="633">
<h2 data-start="635" data-end="686">1. Modelos de Detección Utilizados en Baloncesto</h2>
<h3 data-start="688" data-end="732">Modelos generales (adaptados al deporte)</h3>
<ul data-start="733" data-end="1197">
<li data-start="733" data-end="878">
<p data-start="735" data-end="878"><strong data-start="735" data-end="764">YOLO (v5, v7, v8, YOLOX):</strong> Alta velocidad (30–60 FPS), precisión competitiva (~50–60% mAP). Muy usados en baloncesto para jugadores y balón.</p>
</li>
<li data-start="879" data-end="957">
<p data-start="881" data-end="957"><strong data-start="881" data-end="909">CenterNet / CenterTrack:</strong> Excelente para objetos centrales como el balón.</p>
</li>
<li data-start="958" data-end="1082">
<p data-start="960" data-end="1082"><strong data-start="960" data-end="990">Faster R-CNN / Mask R-CNN:</strong> Alta precisión (~70–80% mAP), pero menor velocidad (~5–10 FPS). Útiles en análisis offline.</p>
</li>
<li data-start="1083" data-end="1194">
<p data-start="1085" data-end="1194"><strong data-start="1085" data-end="1112">DETR / Deformable DETR:</strong> Modelos con transformers, muy precisos pero lentos. Aplicables con buen hardware.</p>
</li>
</ul>
<h3 data-start="1198" data-end="1224">Modelos especializados</h3>
<ul data-start="1225" data-end="1541">
<li data-start="1225" data-end="1314">
<p data-start="1227" data-end="1314"><strong data-start="1227" data-end="1256">DeepSportLab (BMVC 2021):</strong> Red unificada para jugadores, balón, pose y segmentación.</p>
</li>
<li data-start="1315" data-end="1436">
<p data-start="1317" data-end="1436"><strong data-start="1317" data-end="1339">TrackID3x3 (2025):</strong> Basado en YOLOX + BoT-SORT para seguimiento y detección en baloncesto 3×3, incluye pose y roles.</p>
</li>
<li data-start="1437" data-end="1541">
<p data-start="1439" data-end="1541"><strong data-start="1439" data-end="1475">Adaptaciones de YOLO para balón:</strong> Ajustes de capas y augmentations para objetos pequeños y rápidos.</p>
</li>
</ul>
<hr data-start="1543" data-end="1546">
<h2 data-start="1548" data-end="1576">2. Datasets Relevantes 📦</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Dataset | Descripción | Tamaño | Anotaciones
-- | -- | -- | --
TeamTrack (CVPRW 2024) | Videos multideporte (fútbol, basket, balonmano) | 279,900 frames, 4.37M cajas | Seguimiento multi-objeto
SportsMOT (2022) | Baloncesto, fútbol y voleibol | 150,000 frames | Detección de jugadores
DeepSportRadar | Baloncesto indoor, cámaras fijas (Keemotion) | 1,456 imágenes | Segmentación de jugadores y balón
TrackID3x3 (2025) | Baloncesto 3x3, indoor/outdoor/drone | 155,797 frames | Cajas, ID, pose (10 keypoints)
DeepSport | Detección y seguimiento en partidos de basket | Variable | Jugadores, balón (público parcial)

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button aria-label="Copiar la tabla" class="hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<blockquote data-start="4926" data-end="5014">
<p data-start="4928" data-end="5014">⚠️ <strong data-start="4931" data-end="4940">Nota:</strong> Los valores son aproximados y dependen de hardware, resolución y dataset.</p>
</blockquote>
<hr data-start="5016" data-end="5019">
<h2 data-start="5021" data-end="5039">6. Conclusiones</h2>
<ul data-start="5041" data-end="5487">
<li data-start="5041" data-end="5141">
<p data-start="5043" data-end="5141"><strong data-start="5043" data-end="5051">YOLO</strong> (y sus variantes) sigue siendo el estándar para detección rápida y precisa en baloncesto.</p>
</li>
<li data-start="5142" data-end="5238">
<p data-start="5144" data-end="5238">Existen modelos especializados que integran pose, ID y balón (como DeepSportLab o TrackID3x3).</p>
</li>
<li data-start="5239" data-end="5330">
<p data-start="5241" data-end="5330">La tendencia es combinar detectores con seguimiento multi-objeto y estimación de postura.</p>
</li>
<li data-start="5331" data-end="5487">
<p data-start="5333" data-end="5487">A pesar de avances, el número de datasets públicos aún es limitado, lo cual limita el entrenamiento desde cero. Se recomienda aplicar <em data-start="5467" data-end="5486">transfer learning</em>.</p>
</li>
</ul>
<hr data-start="5489" data-end="5492">
<h2 data-start="5494" data-end="5515">🔗 Recursos Útiles</h2>
<ul data-start="5517" data-end="5860">
<li data-start="5517" data-end="5619">
<p data-start="5519" data-end="5619"><a data-start="5519" data-end="5619" rel="noopener" target="_new" class="cursor-pointer">DeepSportLab (BMVC 2021)</a></p>
</li>
<li data-start="5620" data-end="5673">
<p data-start="5622" data-end="5673"><a data-start="5622" data-end="5673" rel="noopener" target="_new" class="cursor-pointer">TeamTrack Benchmark</a></p>
</li>
<li data-start="5674" data-end="5728">
<p data-start="5676" data-end="5728"><a data-start="5676" data-end="5728" rel="noopener" target="_new" class="" href="https://arxiv.org/abs/2406.05039">TrackID3x3 Paper</a></p>
</li>
<li data-start="5729" data-end="5798">
<p data-start="5731" data-end="5798"><a data-start="5731" data-end="5798" rel="noopener" target="_new" class="" href="https://github.com/ultralytics/ultralytics">YOLOv8 by Ultralytics</a></p>
</li>
<li data-start="5799" data-end="5860">
<p data-start="5801" data-end="5860"><a data-start="5801" data-end="5860" rel="noopener" target="_new" class="" href="https://github.com/SportsMOT/SportsMOT">SportsMOT Dataset</a></p></li></ul><!--EndFragment-->
</body>
</html>Estado del Arte en Detección de Objetos para Baloncesto con Visión por Computador 🏀🔍
Este documento resume la investigación actual (2024-2025) en modelos, datasets y frameworks utilizados para la detección de objetos en el contexto del baloncesto, incluyendo jugadores, balón, posiciones y elementos del campo, tanto con cámaras fijas como móviles. Se incluyen enfoques académicos, soluciones open-source, benchmarks y consideraciones técnicas.

1. Modelos de Detección Utilizados en Baloncesto
Modelos generales (adaptados al deporte)
YOLO (v5, v7, v8, YOLOX): Alta velocidad (30–60 FPS), precisión competitiva (~50–60% mAP). Muy usados en baloncesto para jugadores y balón.

CenterNet / CenterTrack: Excelente para objetos centrales como el balón.

Faster R-CNN / Mask R-CNN: Alta precisión (~70–80% mAP), pero menor velocidad (~5–10 FPS). Útiles en análisis offline.

DETR / Deformable DETR: Modelos con transformers, muy precisos pero lentos. Aplicables con buen hardware.

Modelos especializados
DeepSportLab (BMVC 2021): Red unificada para jugadores, balón, pose y segmentación.

TrackID3x3 (2025): Basado en YOLOX + BoT-SORT para seguimiento y detección en baloncesto 3×3, incluye pose y roles.

Adaptaciones de YOLO para balón: Ajustes de capas y augmentations para objetos pequeños y rápidos.

2. Datasets Relevantes 📦
Dataset	Descripción	Tamaño	Anotaciones
TeamTrack (CVPRW 2024)	Videos multideporte (fútbol, basket, balonmano)	279,900 frames, 4.37M cajas	Seguimiento multi-objeto
SportsMOT (2022)	Baloncesto, fútbol y voleibol	150,000 frames	Detección de jugadores
DeepSportRadar	Baloncesto indoor, cámaras fijas (Keemotion)	1,456 imágenes	Segmentación de jugadores y balón
TrackID3x3 (2025)	Baloncesto 3x3, indoor/outdoor/drone	155,797 frames	Cajas, ID, pose (10 keypoints)
DeepSport	Detección y seguimiento en partidos de basket	Variable	Jugadores, balón (público parcial)

3. Papers Académicos Destacados 🧠
TrackID3x3: Basketball Tracking Benchmark with Role and Pose Labels
Yamada et al., 2025. Introduce el dataset y métrica TI-HOTA para baloncesto 3x3.

DeepSportLab: Joint Ball and Player Detection for Team Sports
Ghasemzadeh et al., BMVC 2021. Detección conjunta de balón, jugadores y pose.

TeamTrack: Large-Scale MOT Benchmark for Team Sports
Scott et al., CVPRW 2024. Benchmark general con 4M cajas anotadas.

Ball Detection in Team Sports with YOLO Variants
Hiemann et al., Sensors 2021. Detección de balón como objeto pequeño en deportes.

MMSports Workshops (2022-2023)
Proyectos con Swin Transformers, HRNet, Cascade-RCNN y segmentación específica en baloncesto.

4. Frameworks y Herramientas Usadas ⚙️
Frameworks de detección:

[YOLOv5 / YOLOv8 - Ultralytics](https://github.com/ultralytics/ultralytics)

[MMDetection](https://github.com/open-mmlab/mmdetection)

[Detectron2](https://github.com/facebookresearch/detectron2)

Seguimiento (Tracking):

[BoT-SORT](https://github.com/mikel-brostrom/Yolov5_StrongSORT_OSNet)

[ByteTrack](https://github.com/ifzhang/ByteTrack)

[DeepSORT](https://github.com/nwojke/deep_sort)

Estimación de pose:

[OpenPose](https://github.com/CMU-Perceptual-Computing-Lab/openpose)

[MMPose](https://github.com/open-mmlab/mmpose)

Visualización y procesamiento:

OpenCV

[PyTorch / TensorFlow](https://pytorch.org/ / https://www.tensorflow.org/)

5. Comparación de Precisión y Velocidad 📊
Modelo	Precisión (mAP)	Velocidad (FPS)	Notas
YOLOv5/v8	50–60%	30–60	Ideal para tiempo real
Faster R-CNN	70–80%	5–10	Alta precisión, lento
DETR	65–75%	5–10	Buen desempeño, requiere recursos
DeepSportLab	~65% (estimado)	~20	Detección + pose + balón en un paso
TrackID3x3 (YOLOX + BoT-SORT)	~80.8% HOTA (indoor)	30–40	Alto rendimiento en basket 3x3

⚠️ Nota: Los valores son aproximados y dependen de hardware, resolución y dataset.

6. Conclusiones
YOLO (y sus variantes) sigue siendo el estándar para detección rápida y precisa en baloncesto.

Existen modelos especializados que integran pose, ID y balón (como DeepSportLab o TrackID3x3).

La tendencia es combinar detectores con seguimiento multi-objeto y estimación de postura.

A pesar de avances, el número de datasets públicos aún es limitado, lo cual limita el entrenamiento desde cero. Se recomienda aplicar transfer learning.

🔗 Recursos Útiles
DeepSportLab (BMVC 2021)

TeamTrack Benchmark

[TrackID3x3 Paper](https://arxiv.org/abs/2406.05039)

[YOLOv8 by Ultralytics](https://github.com/ultralytics/ultralytics)

[SportsMOT Dataset](https://github.com/SportsMOT/SportsMOT)

<html>
<body>
<!--StartFragment--><html><head></head><body>
Dataset | Descripción | Tamaño | Anotaciones
-- | -- | -- | --
TeamTrack (CVPRW 2024) | Videos multideporte (fútbol, basket, balonmano) | 279,900 frames, 4.37M cajas | Seguimiento multi-objeto
SportsMOT (2022) | Baloncesto, fútbol y voleibol | 150,000 frames | Detección de jugadores
DeepSportRadar | Baloncesto indoor, cámaras fijas (Keemotion) | 1,456 imágenes | Segmentación de jugadores y balón
TrackID3x3 (2025) | Baloncesto 3x3, indoor/outdoor/drone | 155,797 frames | Cajas, ID, pose (10 keypoints)
DeepSport | Detección y seguimiento en partidos de basket | Variable | Jugadores, balón (público parcial)

</body></html><!--EndFragment-->
</body>
</html>