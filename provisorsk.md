<html>
<body>
<!--StartFragment-->
<section id="smarts-reference">
--
   <h4>SMARTS Reference<a class="headerlink" href="#smarts-reference" title="Link to this heading">¶</a></h4>
   <p><em>Note</em> that the text versions of the tables below include some backslash characters to
   escape special characters. This is a wart from the documentation system we are using.
   Please ignore those characters.</p>
   <section id="atoms">
   <h5>Atoms<a class="headerlink" href="#atoms" title="Link to this heading">¶</a></h5>
   <table class="docutils align-default">
   <thead>
   <tr class="row-odd"><th class="head"><p>Primitive</p></th>
   <th class="head"><p>Property</p></th>
   <th class="head"><p>“Default value”</p></th>
   <th class="head"><p>Range?</p></th>
   <th class="head"><p>Notes</p></th>
   </tr>
   </thead>
   <tbody>
   <tr class="row-even"><td><p>a</p></td>
   <td><p>“aromatic atom”</p></td>
   <td></td>
   <td></td>
   <td></td>
   </tr>
   <tr class="row-odd"><td><p>A</p></td>
   <td><p>“aliphatic atom”</p></td>
   <td></td>
   <td></td>
   <td></td>
   </tr>
   <tr class="row-even"><td><p>d</p></td>
   <td><p>“non-hydrogen degree”</p></td>
   <td><p>1</p></td>
   <td><p>Y</p></td>
   <td><p>extension</p></td>
   </tr>
   <tr class="row-odd"><td><p>D</p></td>
   <td><p>“explicit degree”</p></td>
   <td><p>1</p></td>
   <td><p>Y</p></td>
   <td></td>
   </tr>
   <tr class="row-even"><td><p>h</p></td>
   <td><p>“number of implicit hs”</p></td>
   <td><p>&gt;0</p></td>
   <td><p>Y</p></td>
   <td></td>
   </tr>
   <tr class="row-odd"><td><p>H</p></td>
   <td><p>“total number of Hs”</p></td>
   <td><p>1</p></td>
   <td></td>
   <td></td>
   </tr>
   <tr class="row-even"><td><p>r</p></td>
   <td><p>“size of smallest SSSR ring”</p></td>
   <td><p>&gt;0</p></td>
   <td><p>Y</p></td>
   <td></td>
   </tr>
   <tr class="row-odd"><td><p>R</p></td>
   <td><p>“number of SSSR rings”</p></td>
   <td><p>&gt;0</p></td>
   <td><p>Y</p></td>
   <td></td>
   </tr>
   <tr class="row-even"><td><p>v</p></td>
   <td><p>“total valence”</p></td>
   <td><p>1</p></td>
   <td><p>Y</p></td>
   <td></td>
   </tr>
   <tr class="row-odd"><td><p>x</p></td>
   <td><p>“number of ring bonds”</p></td>
   <td><p>&gt;0</p></td>
   <td><p>Y</p></td>
   <td></td>
   </tr>
   <tr class="row-even"><td><p>X</p></td>
   <td><p>“total degree”</p></td>
   <td><p>1</p></td>
   <td><p>Y</p></td>
   <td></td>
   </tr>
   <tr class="row-odd"><td><p>z</p></td>
   <td><p>“number of heteroatom neighbors”</p></td>
   <td><p>&gt;0</p></td>
   <td><p>Y</p></td>
   <td><p>extension</p></td>
   </tr>
   <tr class="row-even"><td><p>Z</p></td>
   <td><p>“number of aliphatic heteroatom neighbors”</p></td>
   <td><p>&gt;0</p></td>
   <td><p>Y</p></td>
   <td><p>extension</p></td>
   </tr>
   <tr class="row-odd"><td><p>*</p></td>
   <td><p>“any atom”</p></td>
   <td></td>
   <td></td>
   <td></td>
   </tr>
   <tr class="row-even"><td><p>+</p></td>
   <td><p>“positive charge”</p></td>
   <td><p>1</p></td>
   <td><p>Y</p></td>
   <td></td>
   </tr>
   <tr class="row-odd"><td><p>++</p></td>
   <td><p>“+2 charge”</p></td>
   <td></td>
   <td></td>
   <td></td>
   </tr>
   <tr class="row-even"><td><p>-</p></td>
   <td><p>“negative charge”</p></td>
   <td><p>1</p></td>
   <td><p>Y</p></td>
   <td></td>
   </tr>
   <tr class="row-odd"><td><p>--</p></td>
   <td><p>“-2 charge”</p></td>
   <td></td>
   <td></td>
   <td></td>
   </tr>
   <tr class="row-even"><td><p>^0</p></td>
   <td><p>“S hybridized”</p></td>
   <td><p>n/a</p></td>
   <td><p>N</p></td>
   <td><p>extension</p></td>
   </tr>
   <tr class="row-odd"><td><p>^1</p></td>
   <td><p>“SP hybridized”</p></td>
   <td><p>n/a</p></td>
   <td><p>N</p></td>
   <td><p>extension</p></td>
   </tr>
   <tr class="row-even"><td><p>^2</p></td>
   <td><p>“SP2 hybridized”</p></td>
   <td><p>n/a</p></td>
   <td><p>N</p></td>
   <td><p>extension</p></td>
   </tr>
   <tr class="row-odd"><td><p>^3</p></td>
   <td><p>“SP3 hybridized”</p></td>
   <td><p>n/a</p></td>
   <td><p>N</p></td>
   <td><p>extension</p></td>
   </tr>
   <tr class="row-even"><td><p>^4</p></td>
   <td><p>“SP3D hybridized”</p></td>
   <td><p>n/a</p></td>
   <td><p>N</p></td>
   <td><p>extension</p></td>
   </tr>
   <tr class="row-odd"><td><p>^5</p></td>
   <td><p>“SP3D2 hybridized”</p></td>
   <td><p>n/a</p></td>
   <td><p>N</p></td>
   <td><p>extension</p></td>
   </tr>
   </tbody>
   </table>
   </section>
   <section id="bonds">
   <h5>Bonds<a class="headerlink" href="#bonds" title="Link to this heading">¶</a></h5>
   <table class="docutils align-default">
   <thead>
   <tr class="row-odd"><th class="head"><p>Primitive</p></th>
   <th class="head"><p>Property</p></th>
   <th class="head"><p>Notes</p></th>
   </tr>
   </thead>
   <tbody>
   <tr class="row-even"><td><p>“”</p></td>
   <td><p>“single or aromatic”</p></td>
   <td><p>“unspecified bonds”</p></td>
   </tr>
   <tr class="row-odd"><td><p>-</p></td>
   <td><p>single</p></td>
   <td></td>
   </tr>
   <tr class="row-even"><td><p>=</p></td>
   <td><p>double</p></td>
   <td></td>
   </tr>
   <tr class="row-odd"><td><p>#</p></td>
   <td><p>triple</p></td>
   <td></td>
   </tr>
   <tr class="row-even"><td><p>:</p></td>
   <td><p>aromatic</p></td>
   <td></td>
   </tr>
   <tr class="row-odd"><td><p>~</p></td>
   <td><p>“any bond”</p></td>
   <td></td>
   </tr>
   <tr class="row-even"><td><p>&#64;</p></td>
   <td><p>“ring bond”</p></td>
   <td></td>
   </tr>
   <tr class="row-odd"><td><p>/</p></td>
   <td><p>“directional”</p></td>
   <td></td>
   </tr>
   <tr class="row-even"><td><p>\</p></td>
   <td><p>“directional”</p></td>
   <td></td>
   </tr>
   <tr class="row-odd"><td><p>-&gt;</p></td>
   <td><p>“dative right”</p></td>
   <td><p>extension</p></td>
   </tr>
   <tr class="row-even"><td><p>&lt;-</p></td>
   <td><p>“dative left”</p></td>
   <td><p>extension</p></td>
   </tr>
   </tbody>
   </table>
   </section>
   <section id="hs-in-smarts">
   <h5>Hs in SMARTS<a class="headerlink" href="#hs-in-smarts" title="Link to this heading">¶</a></h5>
   <p>Hs in SMARTS are interpreted as hydrogen atoms if the equivalent atom expression would also be a valid SMILES; otherwise they are interpreted as a query for any atom with a single attached hydrogen.</p>
   <p>Some examples:</p>
   <table class="docutils align-default">
   <thead>
   <tr class="row-odd"><th class="head"><p>SMARTS</p></th>
   <th class="head"><p>Interpretation</p></th>
   </tr>
   </thead>
   <tbody>
   <tr class="row-even"><td><p>[H]</p></td>
   <td><p>[#1]</p></td>
   </tr>
   <tr class="row-odd"><td><p>[H+]</p></td>
   <td><p>[#1+]</p></td>
   </tr>
   <tr class="row-even"><td><p>[H,Cl]</p></td>
   <td><p>[*H1,Cl]</p></td>
   </tr>
   <tr class="row-odd"><td><p>[HH]</p></td>
   <td><p>[*H1;*H1]</p></td>
   </tr>
   </tbody>
   </table>

<!--EndFragment-->
</body>
</html><section id="smarts-reference">
<h4>SMARTS Reference<a class="headerlink" href="[#smarts-reference](https://www.rdkit.org/docs/RDKit_Book.html#smarts-reference)" title="Link to this heading">¶</a></h4>
<p><em>Note</em> that the text versions of the tables below include some backslash characters to
escape special characters. This is a wart from the documentation system we are using.
Please ignore those characters.</p>
<section id="atoms">
<h5>Atoms<a class="headerlink" href="[#atoms](https://www.rdkit.org/docs/RDKit_Book.html#atoms)" title="Link to this heading">¶</a></h5>
<table class="docutils align-default">
<thead>
<tr class="row-odd"><th class="head"><p>Primitive</p></th>
<th class="head"><p>Property</p></th>
<th class="head"><p>“Default value”</p></th>
<th class="head"><p>Range?</p></th>
<th class="head"><p>Notes</p></th>
</tr>
</thead>
<tbody>
<tr class="row-even"><td><p>a</p></td>
<td><p>“aromatic atom”</p></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="row-odd"><td><p>A</p></td>
<td><p>“aliphatic atom”</p></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="row-even"><td><p>d</p></td>
<td><p>“non-hydrogen degree”</p></td>
<td><p>1</p></td>
<td><p>Y</p></td>
<td><p>extension</p></td>
</tr>
<tr class="row-odd"><td><p>D</p></td>
<td><p>“explicit degree”</p></td>
<td><p>1</p></td>
<td><p>Y</p></td>
<td></td>
</tr>
<tr class="row-even"><td><p>h</p></td>
<td><p>“number of implicit hs”</p></td>
<td><p>&gt;0</p></td>
<td><p>Y</p></td>
<td></td>
</tr>
<tr class="row-odd"><td><p>H</p></td>
<td><p>“total number of Hs”</p></td>
<td><p>1</p></td>
<td></td>
<td></td>
</tr>
<tr class="row-even"><td><p>r</p></td>
<td><p>“size of smallest SSSR ring”</p></td>
<td><p>&gt;0</p></td>
<td><p>Y</p></td>
<td></td>
</tr>
<tr class="row-odd"><td><p>R</p></td>
<td><p>“number of SSSR rings”</p></td>
<td><p>&gt;0</p></td>
<td><p>Y</p></td>
<td></td>
</tr>
<tr class="row-even"><td><p>v</p></td>
<td><p>“total valence”</p></td>
<td><p>1</p></td>
<td><p>Y</p></td>
<td></td>
</tr>
<tr class="row-odd"><td><p>x</p></td>
<td><p>“number of ring bonds”</p></td>
<td><p>&gt;0</p></td>
<td><p>Y</p></td>
<td></td>
</tr>
<tr class="row-even"><td><p>X</p></td>
<td><p>“total degree”</p></td>
<td><p>1</p></td>
<td><p>Y</p></td>
<td></td>
</tr>
<tr class="row-odd"><td><p>z</p></td>
<td><p>“number of heteroatom neighbors”</p></td>
<td><p>&gt;0</p></td>
<td><p>Y</p></td>
<td><p>extension</p></td>
</tr>
<tr class="row-even"><td><p>Z</p></td>
<td><p>“number of aliphatic heteroatom neighbors”</p></td>
<td><p>&gt;0</p></td>
<td><p>Y</p></td>
<td><p>extension</p></td>
</tr>
<tr class="row-odd"><td><p>*</p></td>
<td><p>“any atom”</p></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="row-even"><td><p>+</p></td>
<td><p>“positive charge”</p></td>
<td><p>1</p></td>
<td><p>Y</p></td>
<td></td>
</tr>
<tr class="row-odd"><td><p>++</p></td>
<td><p>“+2 charge”</p></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="row-even"><td><p>-</p></td>
<td><p>“negative charge”</p></td>
<td><p>1</p></td>
<td><p>Y</p></td>
<td></td>
</tr>
<tr class="row-odd"><td><p>--</p></td>
<td><p>“-2 charge”</p></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="row-even"><td><p>^0</p></td>
<td><p>“S hybridized”</p></td>
<td><p>n/a</p></td>
<td><p>N</p></td>
<td><p>extension</p></td>
</tr>
<tr class="row-odd"><td><p>^1</p></td>
<td><p>“SP hybridized”</p></td>
<td><p>n/a</p></td>
<td><p>N</p></td>
<td><p>extension</p></td>
</tr>
<tr class="row-even"><td><p>^2</p></td>
<td><p>“SP2 hybridized”</p></td>
<td><p>n/a</p></td>
<td><p>N</p></td>
<td><p>extension</p></td>
</tr>
<tr class="row-odd"><td><p>^3</p></td>
<td><p>“SP3 hybridized”</p></td>
<td><p>n/a</p></td>
<td><p>N</p></td>
<td><p>extension</p></td>
</tr>
<tr class="row-even"><td><p>^4</p></td>
<td><p>“SP3D hybridized”</p></td>
<td><p>n/a</p></td>
<td><p>N</p></td>
<td><p>extension</p></td>
</tr>
<tr class="row-odd"><td><p>^5</p></td>
<td><p>“SP3D2 hybridized”</p></td>
<td><p>n/a</p></td>
<td><p>N</p></td>
<td><p>extension</p></td>
</tr>
</tbody>
</table>
</section>
<section id="bonds">
<h5>Bonds<a class="headerlink" href="[#bonds](https://www.rdkit.org/docs/RDKit_Book.html#bonds)" title="Link to this heading">¶</a></h5>
<table class="docutils align-default">
<thead>
<tr class="row-odd"><th class="head"><p>Primitive</p></th>
<th class="head"><p>Property</p></th>
<th class="head"><p>Notes</p></th>
</tr>
</thead>
<tbody>
<tr class="row-even"><td><p>“”</p></td>
<td><p>“single or aromatic”</p></td>
<td><p>“unspecified bonds”</p></td>
</tr>
<tr class="row-odd"><td><p>-</p></td>
<td><p>single</p></td>
<td></td>
</tr>
<tr class="row-even"><td><p>=</p></td>
<td><p>double</p></td>
<td></td>
</tr>
<tr class="row-odd"><td><p>#</p></td>
<td><p>triple</p></td>
<td></td>
</tr>
<tr class="row-even"><td><p>:</p></td>
<td><p>aromatic</p></td>
<td></td>
</tr>
<tr class="row-odd"><td><p>~</p></td>
<td><p>“any bond”</p></td>
<td></td>
</tr>
<tr class="row-even"><td><p>&#64;</p></td>
<td><p>“ring bond”</p></td>
<td></td>
</tr>
<tr class="row-odd"><td><p>/</p></td>
<td><p>“directional”</p></td>
<td></td>
</tr>
<tr class="row-even"><td><p>\</p></td>
<td><p>“directional”</p></td>
<td></td>
</tr>
<tr class="row-odd"><td><p>-&gt;</p></td>
<td><p>“dative right”</p></td>
<td><p>extension</p></td>
</tr>
<tr class="row-even"><td><p>&lt;-</p></td>
<td><p>“dative left”</p></td>
<td><p>extension</p></td>
</tr>
</tbody>
</table>
</section>
<section id="hs-in-smarts">
<h5>Hs in SMARTS<a class="headerlink" href="[#hs-in-smarts](https://www.rdkit.org/docs/RDKit_Book.html#hs-in-smarts)" title="Link to this heading">¶</a></h5>
<p>Hs in SMARTS are interpreted as hydrogen atoms if the equivalent atom expression would also be a valid SMILES; otherwise they are interpreted as a query for any atom with a single attached hydrogen.</p>
<p>Some examples:</p>
<table class="docutils align-default">
<thead>
<tr class="row-odd"><th class="head"><p>SMARTS</p></th>
<th class="head"><p>Interpretation</p></th>
</tr>
</thead>
<tbody>
<tr class="row-even"><td><p>[H]</p></td>
<td><p>[#1]</p></td>
</tr>
<tr class="row-odd"><td><p>[H+]</p></td>
<td><p>[#1+]</p></td>
</tr>
<tr class="row-even"><td><p>[H,Cl]</p></td>
<td><p>[*H1,Cl]</p></td>
</tr>
<tr class="row-odd"><td><p>[HH]</p></td>
<td><p>[*H1;*H1]</p></td>
</tr>
</tbody>
</table>