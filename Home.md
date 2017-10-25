<p>
    <em>Composition du groupe : </em>
</p>
<p>
    - Simon Fauconnier
</p>
<p>
    - Steve Henriquet
</p>
<p>
    <em>URL repository Github :</em>
</p>
<p>
    <a href="https://github.com/mitraillet/ScrabbleJava" target="_blank">
        https://github.com/mitraillet/ScrabbleJava
    </a>
</p>
<p>
    <em>Cahier des charges :</em>
</p>
<ul>
    <li>
        Nom : Scrabble
    </li>
    <li>
        Langage : Java
    </li>
</ul>
<p>
    · Cours : Développement informatique avancé orienté applications
</p>
<p>
    <em>Descriptif du projet :</em>
</p>
<p>
    Le produit fini sera un jeu de Scrabble multijoueur (2 joueurs maximum).
</p>
<p>
    <em>Règle : </em>
</p>
<p>
    Le jeu se déroule en tour par tour et pour désigner le premier joueur,
    chaque joueur tire une lettre, celui possédant la plus proche du « A » tire
    en premier les 7 lettres et commence. Le but est de former des mots avec
    ses lettres pour marquer un certain nombre de points (cf. plus loin).
</p>
<p>
    Les points sont calculés en fonction de la valeur de chaque lettre et de
    possible bonus dispersé sur le plateau. Le jeu se termine lorsqu’un joueur
    n’a plus de lettre ou lorsqu’il lui est impossible de former un mot.
</p>
<p>
    <em>Implémentation :</em>
</p>
<p>
    <em>Le jeu sera composé de :</em>
</p>
<p>
    · Un plateau de jeu (15x15) avec certaines cases bonus dispersées sur ce
    dernier suivant le pattern suivant :
</p>
<p align="center">
    <img
        src="https://img4.hostingpics.net/pics/111232plateauScrabble.png"
        height="333"
        width="333"
        border="0"
    />
</p>
<p>
    Le premier mot doit être posé sur l’étoile au centre du plateau.
</p>
<p>
    · Les joueurs commenceront avec 7 lettres aléatoirement choisies dans la
    sélection suivante :
</p>
<p>
    o <em>0 point</em> : <strong>Joker</strong> × 2
</p>
<p>
o <em>1 point</em> : <strong>E</strong> ×15, <strong>A</strong> ×9,<strong>I</strong> ×8, <strong>N</strong> ×6, <strong>O</strong> ×6,<strong>R</strong> ×6, <strong>S</strong> ×6, <strong>T</strong> ×6,    <strong>U</strong> ×6, <strong>L</strong> ×5
</p>
<p>
o <em>2 points</em> : <strong>D</strong> ×3, <strong>M</strong> × 3,    <strong>G</strong> ×2
</p>
<p>
o <em>3 points</em> : <strong>B</strong> × 2, <strong>C</strong> × 2,    <strong>P</strong> × 2
</p>
<p>
o <em>4 points</em> : <strong>F</strong> ×2, <strong>H</strong> ×2,    <strong>V</strong> ×2
</p>
<p>
    o <em>8 points</em> : <strong>J</strong> × 1, <strong>Q</strong> × 1
</p>
<p>
o <em>10 points</em> : <strong>K</strong> ×1, <strong>W</strong> ×1,    <strong>X</strong> ×1, <strong>Y</strong> ×1, <strong>Z</strong> ×1
</p>
<p>
    Lorsqu’une lettre est piochée, son nombre d’instances dans « le sac » est
    décrémenté.
</p>
<p>
    Chaque lettre correspond à un certain nombre de points (voir liste
    ci-dessus).
</p>
<p>
    Lors de son tour, un joueur peut, soit poser un mot sur le plateau (de haut
    en bas et de gauche à droite), soit remettre l’entièreté ou une partie
    lettres dans « le sac », soit passer son tour.
</p>
<p>
    Lorsque le joueur réussit à poser toutes ses lettres, il réalise un
    « Scrabble » et marque immédiatement 50 points bonus.
</p>
<p>
    Les points sont comptés en fonction de la valeur des lettres (voir liste
    ci-dessus) et, éventuellement des bonus du plateau. Un bonus est activé si
    le mot est posé sur ce dernier. Un mot peut être posé sur plusieurs bonus,
    les effets sont cumulables mais les bonus ne peuvent être utilisés qu’une
    seule fois.
</p>
<p>
    Un mot doit utiliser une lettre d’un mot déjà présent sur le plateau ou le
    complétant, cette lettre est comptée dans les points.
</p>
<p>
    Si un mot en colle un autre, les points de tous les nouveaux mots sont
    comptés.
</p>
<p>
    Les mots sont vérifiés grâce à un dictionnaire, les noms propres, les
    sigles et abréviations, les expressions composées et les symboles chimiques
    sont invalides à contrario, les verbes conjugués et les onomatopées sont
    autorisés. Les nouveaux mots formés au placement d’un mot sont aussi
    vérifiés.
</p>
