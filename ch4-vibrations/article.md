# CH4 Anharmonic Vibrations project and moving to industry

After the successful development of [Infia spectrum analysis program](/post/infia) at Helsinki University Physical Chemistry laboratory in 1996-1998, professor Halonen suggested to return to the theoretical work on Methane (CH4) anharmonous vibrational model development.

While the earlier [Arsine vibrations software project](/post/death-by-fortran-common-block) had come to dead end, this time the prospects looked much more promising:

1. Instead of being thrown to molecular quantum mechanical calculations with very few relevant courses studied, this time I had completed all major courses in quantum chemistry.
1. Instead of debug some old obscure 10 000 line Fortran 66 codes, this time I was planning to develop my own clean SW with [Mathematica](https://en.wikipedia.org/wiki/Wolfram_Mathematica), a powerful [Lisp](https://en.wikipedia.org/wiki/Lisp_(programming_language))-like symbolic programming language.
1. Instead of our professor Lauri Halonen being on a sabbatical at USA, he would be available for guidance at Helsinki

The work was to be done in co-operation and with additional guidance from professor [**Raffaele Guido Della Valle**](https://scholar.google.com/citations?user=Mo6RK44AAAAJ&hl=en) and researcher [**Elisabetta Venuti**](https://www.unibo.it/sitoweb/elisabetta.venuti/en) from University of Bologna, Italy. So I traveled for one month to Bologna in September 1998 to spend with them and plan for the project. Some [photos from the trip](https://photos.app.goo.gl/vZALiirVS5pqNZvt7).

![Raffaelle, Elisabetta and Robert in Italy](raffaelle-elisabetta-robert.jpg)

<small>Raffaelle, Elisabetta and myself in Bologna in 1998</small>

## Symmetry to the rescue

During the fall and winter, I proceeded in the development of the CH4 vibrational model development and programming with Mathematica. For a molecular vibrational quantum mechanical model, the vibrational potential energy is typically modeled as a *Taylor polynomial expansion* in its internal coordinates. The aim is then to determine parameters of this model from experimental data so we get description of internal forces in the molecule in any configuration. 

Methane CH4 has five atoms each one having three coordinates (x,y,z) giving total 15 coordinates or *degrees of freedom*. From these we can separate 3 degrees of freedom for the translation of the total molecule and 3 degrees of freedom for rotation, leaving 9 degrees of freedom for internal vibrations. This was still considered *a lot* for general vibrational analysis because the number of terms in the potential energy Taylor expansion grows very rapidly as a function of the coordinates and polynomial order. 

*Variation method* is used to solve the vibrational quantum mechanical problem. The method requires *diagonalization* of square matrix which has size equal to the number of terms in the potential-energy expansion. The computational complexity of such diagonalization grows to the third power O(N^3) as function of the matrix size. Therefore the increasing of number of degrees of freedom quickly makes a the general vibrational problem too slow to solve even on a supercomputer.

But Methane is not any random five-atom molecule: it is highly *symmetric* and this symmetry allows simplifications in its vibrational analysis. It belongs to *tetrahedral point group* because the hydrogen-atoms occupy vertices of regular tetrahedron. From symmetry analysis of the molecule, it turns out that the 9 vibrational degrees of freedom lead into only four types of vibrations with different symmetries: symmetric stretching with "A1" symmetry, double degenerate bending with "E" symmetry, Triply degenerate asymmetric stretching with "T2" symmetry and Triply degenerate asymmetric bending with "T2" symmetry. 

It turns out, that the symmetry allows us to separately calculate the vibratinal problem for each symmetry species since the matrix elements coupling different symmetry species will necessarily become zero. This allows us instead of diagonalizing one huge matrix to diagonalize multiple smaller matrices, reducing the computation significantly. This freed computational capacity can then be used to include more higher-order potential-energy terms in the Taylor expansions than we could in non-symmetric calculation, leading into more accurate model.

## Hunting for a false bug

Mathematica was very useful tool for the task, since it excels in handling of large symbolic formulas in addition to numerical calculations. Making Taylor expansions with hundrets of terms and transforming between internal coordinates to symmetry coordinates happend with ease. 




Confirming validity of symmetric code by making corresponding non-symmetric calculation and validating same results.
Did not correspond and Lauri kept saying that there must be bug in my code, many long weeks I was debugging my code, verifying and double-checking everything, simplifying and simplifying the comparison.

----------

In Aberdeen Sprint 1999 Xiao-Gong Wang, kiinalainen Britanniassa työskenetelevä Post Doc.

Esitti metaanin väeähtelyjä koskevan tutkimuksensa, joka oli juuri sitä

mitä minä olin ollut tekemässä. Minun täytyi vaihtaa aihetta.

(Wang did proceed in later years to publish many articles in the area)



(vrt yritysmaailma, jossa ei tarvitse olla maailman etunenässä vaan riittää että tekee "good job")



Beginning of the End



Syksyllä 1999 it was clear Halonen too that I was somewhat burned out



Tried something simpler: synthesis of DCCBr and more measurements. Setting out vacuum line.

(failure when the more advanced theoretical work did not pan out)







---





Did I learn in the end what matter really is? Asked Halonen if wavefunction is really existing of just a mathematical tool. Wikipedia says: "A wave function in quantum physics is a mathematical description of the quantum state of an isolated quantum system. [...] For a given system, the choice of which commuting degrees of freedom to use is not unique, and correspondingly the domain of the wave function is also not unique." -> same system can be descibed (validly) with many different wave functions -> not real.  Also not real in the sense that has dimensions as number of degrees of freedom. 



QED (Quantum ElectroDynamics goes further anyway)



-----





Why did I leave for the industry?





The ghost of my father was guiding me but also stressing me when progress was stalled again and again. There are many stories of people struggling to rise from the shadow of their successful fathers, trying to rise to be worthy and adequate. It is at the same time ridiculous, ironic and frustrating that even the ghost of a father can create same effect - how futile it is to try to be worthy and adequate for a ghost, to strive for approval of the deceased? 



Stress was high



I love science and programming. 



Three failed projects provided depressing statistics for future prospects.



It's a blessing to want something, to have passion and work hard for that. But there must be balance to everything: to want something too much and too stubbornly can become a curse because then setbacks are taken too hard and there is too little flexibility, too much  "banging head againt wall" when things get hard. 



Meaning of life "Each one of us should carry a load as heavy as we can carry but no heavier"



Compare to industry (i had though running after the money in companies produced stress, but...)



Negative cycle from stress and creative work.



Halonen away (two times)



No psychological support (mostly only technical). Compare industry where psychological well-being of employees is important



I did really not want to leave. I had been extremely determined: "Academic career or Death." Fortunately did not quite come to death, but 



Opportuity: 2000 dotcom boom demand for developers, found chemistry-related SW work. During my 22 years in companies as SW developers, there have been moments of stress but never as high as on moments during the later part of my physical chemistry research. I did promise myself when I left that I will in future always be more flexible, that I will not let any aspect of career to become such an obession for me that I proceed . Giving up, moving on, trying someting different can sometimes be the best option.



Had got married and my wife was expcting our first child. This was a big cange and probably prompted somewhat out-of-the-box pondering of meaning of life and possibility for bigger changes in other areas of life like career as well. (Perhaps even worry of how I could be responsible and caring father for my child I had a work that sucked all energy from me in form of semi-continuos burn-outs)



Money did not play big role, but prospect of double salary when starting a family was still an advantage. And while it did not contibute much to my departure, it has probably contributed more to my later unwillingness to go return to academic career) 



Sheer co-incidence. Even with the pressure and reasons to move away, I could not 



It is worth noting the implication, that in the end the most successful project in my research career - Infia - was not a project suggested my professor, whereas from all the projects suggested by my professor and colleagues, one out of four succeeded and three lead to dead-ends for various reasons. There might be a lesson to consider here for people aspiring for academic research careers (or perhaps I was just unlucky)

...

After I had worked 6 months at Labsystems, Lauri Halonen called and suggested to return to finish PhD work. He gave reasons:.... (1) PhD needed if going to have academic career,  feeling of    

I thanked him for his but told I am not convinced of his reasons. Perhaps

...

15 years alter we met with Halonen in a    "It was the my biggest failure to let you go"    (still bit surprising considering that I did not succeed in producing novel theoretical contributions - the most valued in science)

---

And Software development has been the enduring passions that started at 9 and was very much present at my Physial Chemistry research years as well and ever since in my work and hobbies. That did not change in my jump to industry. But ...

Afterwards occasionally having recurring dream where I returned to University research, returned further development of spectrum analysis software. There was happiness in such dreams, showing that there was not full closure in the way my attempts for academic world ended.

...

Later developments of Tuomas Lukka, getting place of Harward Fellows group, trying to solve Go-game problem for 3 years (without success), returning to Finland and university of Jyväskylä computer science, later also getting stressed about the academic world and leaving to be programmer in industy like myself.

"Akateemista ympäristöä enemmän häntä alkoi kuitenkin viehättää yksityinen sektori. - Koin akateemisessa maailmassa vieraaksi sen, että piti löytämällä löytää jotain uutta - olipa se tärkeää tai ei. Yksityisellä puolella tarpeellisuudelle on selvä testi: haluaako joku maksaa siitä. Minua motivoi työn hyöty. Toinen yliopistoyhteisössä Lukkaa häirinnyt asia oli akateeminen vapaus. Minulle se ei sovi kovin hyvin. " 



2007 täysillä yritysmaailmaan. founding Zen robotics (link to article) developing AI-algorithms for machine vision, now intependent software consultant.

https://www.tiede.fi/artikkeli/jutut/artikkelit/robotti_saa_alyn_ja_tunteet 



..



Later I found some articles of my father that showed his interest in physics aspects of biochemistry, physical biochemistry.



Biochemistry and physical chemistry I perhaps aimed to know him and get closer to him.



.....



Reflecting on my choice now in 2022, after 22 years as software developer in industry

* Career has been successful and I have been mostly happy (sometimes elevates stress levels, be never like at the university)

* could things have gone in other way?

* money problem in academic career, applying for money - that could provide additional stress which I did not have

* need to be best in some area

* companies have mechanisms for wellbeing

* also cases where software-projects have lead to dead-ends or cancelled by external forces after extensive work. Those also produced moments of upset, but the mental impact of those has been smaller than the dead-end projects at University. Why? Partly since I have been getting used to and grown up to be more mature and stable. Partly because there has been bigger teams sharing the work and hit (shared joy is double joy, shared sadness is half sadness). Partly because in career at industry companies, any learning and experience in a job is advancing my career / CV in itself without need for additional publications or degrees.

