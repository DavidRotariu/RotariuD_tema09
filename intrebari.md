Utilizarea texturilor cu si fara transparenta:



Fara transparenta: textura acopera complet suprafata obiectului, totul devine opac. Geometria de sub textura nu se mai vede si nu apar probleme de randare.



Cu transparenta: zonele transparente permit sa vezi obiectele din spate. Este necesara activarea blending-ului. Pot aparea efecte de semitransparenta sau decupaje. Ordinea de randare devine importanta (se deseneaza de la spate spre fata) pentru a evita artefactele.



Formate de imagine folosite in texturare OpenGL:



OpenGL nu incarca direct fisiere de imagine, sunt necesare biblioteci externe (stb\_image, FreeImage, DevIL). Formate comune:



BMP: fara transparenta, necomprimat, simplu.



PNG: admite transparenta (alpha), compresie fara pierderi.



JPG/JPEG: fara transparenta, compresie cu pierderi, bun pentru fotografii.



TGA: poate avea transparenta, folosit in aplicatii grafice.



DDS: format optimizat pentru texturi, suporta compresie si mipmaps.



Efectul modificarii culorii RGB asupra unui obiect texturat:



In modul "modulate", culoarea obiectului se inmulteste cu culoarea texturii. Obiect alb = textura normala, obiect gri = textura mai intunecata, obiect colorat = textura este colorata in acea nuanta.



Exemple: rosu (1,0,0) inmultit cu verde (0,1,0) rezulta negru.



In modul "replace/decal", culoarea obiectului este ignorata si se foloseste doar textura.



Diferente intre scena texturata cu iluminare activata si dezactivata:



Iluminare dezactivata: textura apare exact cu culorile originale. Suprafata este plata, fara umbre, fara reflexii, fara efecte de lumina. Aspect 2D.



Iluminare activata: textura este influentata de lumina (ambientala, difuza, speculara). Apar umbre, zone luminoase si zone intunecate. Obiectele par mai realiste si tridimensionale.

