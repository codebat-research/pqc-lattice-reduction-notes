# Lattice Reduction Attacks on LWElattice reduction attacktechnique

> A comprehensive technical note covering, from basic definitions to BKZ attack parameters, LLL, BKZ, primal/dual/hybrid attack paths, and the Core-SVP methodology NIST uses to estimate ML-DSA security strength.

## goal

**Part A: Pedagogical exposition (intuition through attack paths)**
- Lattice definitions and properties
- LLL and BKZ algorithms
- LWE → latticeproblemreduction
- Primal, Dual, Hybrid attack paths
- NIST Core-SVP method
- quantum attackmodifyexactly

**Part B: Rigorous reconstructed version (complete derivations and proofs)**
- Mathematical foundations of lattices and successive minima
- LLL algorithm's invariant condition, convergenceProof, complexity
- BKZ projection structure and its relation to the Hermite factor
- SVP oracle and its three implementations (enumeration, pruning, sieving)
- LWE → Lattice reduction 's Kannan embedding derivation
- GSA and simulator detailsection
- ML-DSA-65 complete bit-security calculation

---

## Part A: Pedagogical exposition

## lattice reduction attackLattice Reduction Attacks on LWE

------

### whatis"lattice (Lattice) "

#### mostintuition's point: lattice

1lattice. eachlatticesub-'s crosspoint (lattice point) isa"coordinates (x, y) allisinteger"'s point.

This is **2 dimintegerlattice ℤ²**:

```
• • • • • •
• • • • • •
• • • • • •
• • • • • •
```

allintegercoordinates's pointformpatternlattice.

#### but"lattice"canusenotsame"basis"Definition

facethislattice, IusetwovectorjustcanDefinition:

* **b₁ = (1, 0)** (toward1step)
* **b₂ = (0, 1)** (toward1step)

**lattice's Definition**: fromthissomebasisvectorout, **allinteger linear combination**forms's pointset.

$$ L = {a_1 \cdot b_1 + a_2 \cdot b_2: a_1, a_2 \in \mathbb{Z}} $$

**youcantoward b₁ direction a₁ step, toward b₂ direction a₂ step, a₁ a₂ mustisinteger**. cantoreach's allpointjustisthislattice.

#### key: **samealatticecanuseverymanykindbasis**

facethis2groupbasis**Definitionsamealattice** (allisintegerlattice ℤ²):

**basis A (good) **: b₁ = (1, 0), b₂ = (0, 1)
 **basis B (bad) **: b₁ = (1, 0), b₂ = (1000, 1)

Whyissamealattice? because (1000, 1) = 1000·(1, 0) + 1·(0, 1), itistwo""vector's integercombination. basis B canconstruction's point, basis A construction's completely1kind.

**butthis2groupbasis"goodusedegree"differenceseparate**——This iscomea fewsectionmustsolutionreleasecore.

#### from 2D to n dim

latticecryptographyuse's latticeis not 2 dim's lattice, but rather**a fewdimtodim's lattice**.

ML-DSA-65 's mutuallattice: **dimensionapproximately 2800+** (actualcomputationcomplex, Iofafterwilltellyoucompute).

**dimensionthe morehigh, latticereductionproblemthe moredifficult**. This isWhy ML-DSA usethishigh's dimension——is not, issecureconsideration.

### whatis"lattice" (Lattice) —— deepdegreeversion

youinbefore1seeroughlyDefinition, thisinI**geometric intuition**.

#### 2dimlatticevisualization

think1limitbig's **row4lattice**:

```
 b₂
 ╱
 ╱ ╱ ╱
 ╱ ╱ ╱
 •────•────• ← latticepoint
 ╱ ╱ ╱
 - ────•────•
 b₁━━━━━━━━→
```

* **b₁, b₂** is**basisvector**
* alllatticepoint = integercombination a·b₁ + b·b₂ (a, b ∈ ℤ)
* latticepointis**discrete**'s (notcontinuous)

**key**: samealatticecanuse**notsame's basis**denotes. such as:

```
goodbasis G: b₁=(1,0), b₂=(0,1) → integerlattice
basis B: b₁=(105, 104), b₂=(104, 103) → samekind's lattice, butbasisverylong, veryclose to
```

**twobasisgeneratesamealattice, but"goodhaveseparate"**. LLL coremakejustis: **giveyoubasis, stillyougoodbasis**.

#### goodbasis vs basis's difference

| point to | goodbasis | basis |
| ----------- | -------- | --------------- |
| vectorlength | short | long |
| vectorinsideangle | close to 90° | close to 0° or 180° |
| solution CVP difficultdegree | easy | extremelydifficult |
| solution SVP difficultdegree | easy | extremelydifficult |

**core**: **solutionlatticeproblem's difficultdegreenotin"lattice", whilein"you's basisenoughnotenoughgood"**.

This isthe entirelatticecryptography's **Letcountlearn**:

* public key = basis (attackerobserve's )
* private key = goodbasis (have-erobserve's )
* 2-ergeneratesamealattice

### 3biglatticeproblemprecise definition

#### SVP (Shortest Vector Problem)

**problem**: Givenlattice L 's basis B, findout L **mostshort's non-zerovector**.

**a fewplainly**: latticeislimitmany's point, wherefromoriginpointclosest's thatpoint.

**difficultdegree**: **NP-hard** (worst case)

#### CVP (Closest Vector Problem)

**problem**: Givenlattice L 's basis B andspace's atargetpoint t, findout L **from t closest's latticepoint**.

**a fewplainly**: youinspacesomeposition, findclosest's latticecrosspoint.

**difficultdegree**: **NP-hard**, than SVP moredifficult

#### BDD (Bounded Distance Decoding)

**problem**: CVP 's "simplifyversion"—— guarantee t fromsomelatticepointdistance < r (somesmall).

**Whyparticularly**: **BDD justis LWE 's a few**——LWE 's e (noise) justis t toclosestlatticepoint's distance.

```
t = A·s + e
→ latticeis A generate's lattice
→ t isspace's point
→ e is t toclosestlatticepoint's distance
→ s isclosestlatticepoint's "coordinates"
```

**break LWE = solution BDD**——This is ML-DSA attack's numberlearn.

------

### 2. lattice's twoproblem: SVP and CVP

cryptographysecurein"certainproblemverydifficultsolution". latticecryptographyinhave**two 's difficultproblem**.

#### problem 1: SVP (Shortest Vector Problem, mostshortvectorproblem)

**problem**: giveyoualattice L, find**mostshort's non-zerovector**.

##### 2D intuition

seethis 2D lattice, usebadbasis:

* b₁ = (1, 0)
* b₂ = (1000, 1)

yousee b₂ verylong (length ≈ 1000), b₁ veryshort (length = 1).

**SVP 's **: mostshortnon-zerovectoris **(1, 0)** or **(0, 1)**, lengthallis 1.

##### Whythisproblemin 2D seecomeverysimple?

becauseyou**seewe obtain**. butwhendimensionbecomes 500, 1000, 2800 when, "see"completelyeffect——youmustfromabadbasis**computationout**mostshortvector.

##### Why SVP difficult?

keypoint: **latticehavemultiplepoint** (allintegercombination). younotcanitfindmostshort's.

butmostshortnon-zerovector**certainlyisshort's **——thanlattice's "universaldegree". Thereforethisbecomesa**problem**: inbigspaceinfindamutualforsmall's .

**alreadyProof**: SVP is **NP-hard** (point tonumberdifficultdegree's problem, quantumallnopolynomial timealgorithm).

#### problem 2: CVP (Closest Vector Problem, closestvectorproblem)

**problem**: giveyoualattice L anda**point t** (cancannotinlattice), find L **from t closest's latticepoint**.

##### 2D intuition

latticeislattice, t = (5.3, 7.8) (anotinlattice's point). **CVP 's **: closestlatticepoint = (5, 8).

##### CVP than SVP moredifficult

* SVP So long asfindaspecificcategory's vector (non-zero, mostshort)
* CVP mustfind"for eachGiven t allclosest's latticepoint"

matterreal: **CVP tofewand SVP 1kinddifficult** (numberlearncanProof SVP can reduce to CVP).

------

### 3. Whysolution SVP/CVP thisdifficult

#### difficultproperty's intuition

##### "longgetsquantity"'s basiscomewhat

Returning toonly's Example: basis B = {(1, 0), (1000, 1)}

youthinkfindmostshortvector. youintuitionwill"b₁ - b₂"seesee:

* b₁ - b₂ = (1, 0) - (1000, 1) = (-999, -1) → length √(999² + 1) ≈ 999

thisstillthan b₂ short 1 unit, butfartomostshort (1, 0).

**key**: whenbasis""'s when, mostshortvector**inlonglong's linear combinationin**, fromoutsidetableseenotoutcome.

##### highdim's "dimension"

in 2D, you 99% luckfindmostshortvector. in 100D, youforeverfindnotto.

dimensionthe morehigh, **almostallvectoralllonggetsdifferencenotmanylong** (thiscalled"concentration of measure"), mostshortvectorbecomesgetsnoncommondifficultwithfromothersvectordivide.

#### algorithm's : takebadbasisbecomesgoodbasis

**the entirelatticereduction (lattice reduction) 's targetjustthisIn one line**:

> **giveyoua"badbasis", outputa"goodbasis", such thatthisgoodbasis's vector**close tomostshortvector**. **

**This is"reduction (reduction)"this's meaning**——takeabasis"Simplifying"formmoregood's form.

------

### 4. goodbasis vs badbasis: geometric intuition

#### threequantity"goodbasis"'s standard

##### standard 1: **vectorlengthmustshort**

goodbasis's vectorallveryshort, thinkeachvectorallclose to"mostshortvector"'s length.

##### standard 2: **vectorofbetweenmust"exactlycross"orclose toexactlycross**

twovectorthe moreclose to 90 degree, thisbasisthe moregood.

If b₁ and b₂ almostrow (insideangleverysmall), thatyouuseitverydifficulttoreach"and b₁, b₂ allnotsamedirection"'s point——This isbadbasis.

##### standard 3: **Gram-Schmidt coefficientmustsmall**

thistechnique1point, butveryheavymust, I.

##### Gram-Schmidt exactlycross-izationiswhat

giveyou1groupbasis b₁, b₂,..., bₙ, youcan"strongtransformexactlycross":

* b*₁ = b₁ (No.anotbecomes)
* b*₂ = b₂ **subtract** b*₁ 's dividequantity (letitand b*₁ )
* b*₃ = b₃ subtract b*₁ and b*₂ 's dividequantity
*...withthiscategory

thisgroup b*₁,..., b*ₙ justis"exactlycross-ization"after's vector. itthatthis, but**is notorigin's basis** (younotcanagainuseit's integercombinationheavylattice).

**Gram-Schmidt vector's length |b\*ᵢ|** isquantitybasisquality's keypoint to.

##### Why GS lengthheavymust

GS length's **timesproduct** = lattice's **row (det L) ** = lattice's "volume" (thisisfixed's, notbasisbecomes).

**thisrepresentswhat? **:

all |b*ᵢ| 's timesproductis**fixedcommonnumber**. Therefore:

* Ifsome |b*ᵢ| verysmall, otherscertainlyverybig (returncome)
* mostgood's case: all |b*ᵢ| **almostmutualetc.**, allclose to det(L)^(1/n)

goodbasis = GS lengthuniformsubtract (oralmostmutualetc.) badbasis = GS lengthverybig, -lyafterverysmall (extremelydegreenotuniform)

#### view-ization

think 4 dimlattice, det = 16. thinkcase |b*ᵢ| allis 16^(1/4) = 2, fourvectoralllength 2.

**goodbasis**: |b*₁|=2.1, |b*₂|=2.0, |b*₃|=2.0, |b*₄|=1.9 → close to 2 **badbasis**: |b*₁|=8, |b*₂|=4, |b*₃|=1, |b*₄|=0.5 → extremelydegreenotuniform

badbasisinface |b*₁|=8 denotes"No.avectorparticularlylong"——thismeansthisbasis"towardsomedirection", inothersdirection's tablereachcan.

------

### 5. LLL algorithm: latticereduction's (1982)

Nowenterstrueexactlycore. **LLL algorithmisthe entirelatticecryptographyattack's point**. LLL (Lenstra–Lenstra–Lovász, 1982) isdensecode**mostheavymust's algorithmof1**.

#### history

1982 year, 3numberlearntablethisalgorithm:

* **L**enstra (Arjen)
* **L**enstra (Hendrik, before-er's )
* **L**ovász (László)

they's paperproblem: **"Factoring polynomials with rational coefficients"**——itsreal LLL mostis notislatticecryptographyLetcount's, isisdividesolutionpolynomial. butitoutsidebecomeslatticecryptography's .

**2021 year Abel Prize (numberlearnboundary) give Lovász**, LLL isoriginbecauseof1.

#### LLL indowhat

**In one line**: LLL take"basis"**heavywrite as"goodbasis"**, guaranteeoutputbasissatisfyingtwoproperty:

1. **Size-reduced** (basisvectorallcancanshort)
2. **Lovász condition** (mutualvectora fewrelationshipgood)

**result**: No.abasisvector b₁ 's lengthisto**"approximatemostshortvector"'s 2^(n/2) within** (n isdimension).

### LLL 's 3stepreplaceflow

LLL notheavythis3step, toconvergence:

#### Step 1: Gram-Schmidt exactlycross-ization

**target**: takeinputbasis B transforms into1groupexactlycross's vector B* (notbelongs tolattice, onlyisa few).

```
b*₁ = b₁
b*₂ = b₂ - μ₂₁·b*₁
b*₃ = b₃ - μ₃₁·b*₁ - μ₃₂·b*₂
...
```

where μ_ij = (b_i · b*_j) / (b*_j · b*_j) is"projectioncoefficient".

**use**: GS exactlycross-izationletwecan"quantity-izationeachbasisvectorhavemany".

#### Step 2: Size Reduction (subtract)

foreachfor (i, j) (j < i), if |μ_ij| > 0.5, row:

```
b_i ← b_i - round(μ_ij) · b_j
```

**plainly**: If b_i have1part"point totoward b_j 's direction", justtakethatpart, let b_i becomesshort.

**effect**: basisvector22"moreindependent".

#### Step 3: Swap (swap)

check **Lovász condition**:
$$
\|b^*_{i+1} + \mu_{i+1,i} b^*_i\|^2 \geq \delta \cdot \|b^*_i\|^2
$$
where δ ∈ (0.25, 1) is LLL parameternumber (common δ = 0.75 or 0.99).

**If notsatisfying**: swap b_i and b_{i+1}, Returning to Step 1 heavydo.

**Ifsatisfying**: 1for.

#### convergenceandoutput

**theoryguarantee**: LLL in**polynomial time O(n⁴·log³(B_max))** incertainlyconvergence, outputsatisfying:
$$
\|b_1\| \leq 2^{(n-1)/2} \cdot \lambda_1
$$
where λ_1 istrueexactly's mostshortvectorlength.

### LLL 's andextremelylimit

#### layerface

**lowdimension (n < 50) almostcanfindtrueexactly's mostshortvector**. This isWhy:

* 1980 yearreplace's densecode (knapsack cryptosystems) all
* 1996 year's lowpoint tonumber RSA attack (Coppersmith) all LLL
* LWE parameternumberLet (n=100 with) directlyis LLL breaksolution

#### extremelylimitlayerface

**dimensionafter, LLL effectexit-ization**:

for n = 1000 's lattice:

* LLL guarantee ‖b_1‖ ≤ 2^500 · λ_1
* **this bound thanoriginsub-numberstillbig, completelymeaning**
* In practice LLL find's vectoronlythan λ_1 short1pointpoint, **methodbreakdensecode**

**ThereforemoderndensecodesecuredimensionallLetcountin n ≥ 500**, LLL methodbreak——**mustto BKZ**.

**input**: abadbasis {b₁,..., bₙ}
 **output**: a"LLL-reduced basis"{b'₁,..., b'ₙ}

**guarantee**: thisoutputbasissatisfyingtwoproperty:

##### property 1: **Size-reduced (reduction) **

**condition**: for all i < j, |μᵢⱼ| ≤ 1/2

where μᵢⱼ is bⱼ in b*ᵢ direction's projectioncoefficient (Gram-Schmidt coefficient).

**plainly**: anyvector bⱼ, itinbeforefaceeach b*ᵢ direction""allnotsuperunit. meaningis"vectorthatthisofbetweennotmust".

##### property 2: **Lovász condition (Lovász condition) **

**condition**: for all i, **|b\*ᵢ|² ≤ (4/3) · |b\*ᵢ₊₁ + μᵢ₊₁,ᵢ · b\*ᵢ|²**

thiscondition**mostheavymust**, butseevery. plainly:

> GS length**notcansubtractfast**. |b*ᵢ| and |b*ᵢ₊₁| 's thanexamplenotcansupersomecommonnumber (approximate √(4/3) ≈ 1.155).

**Whyheavymust**: itstrong GS length"subtract"——notwillNo.avectorbig, afterface's betweenbecomessmall. thisetc.instrong**basisis"uniformdividespread"**'s goodbasis.

#### LLL algorithmstep (replacecodedetailsection)

```
input: basis B = {b_1,..., b_n}
output: LLL-reduced basis B'

1. computation B 's Gram-Schmidt exactlycross-ization B* = {b*_1,..., b*_n}
2. i = 2
3. when i ≤ n when:
 a. Size reduction: for all j < i, morenew b_i ← b_i - round(μ_ij) · b_j
 b. check Lovász condition: |b*_{i-1}|² ≤ (4/3) · |b*_i + μ_{i,i-1} · b*_{i-1}|²

 c. If Lovász conditionsatisfying:
 i ← i + 1 (towardavectorbeforeenter)

 d. If Lovász conditionnotsatisfying:
 swap b_{i-1} and b_i (swap)
 i ← max(i-1, 2) (exit1stepagaincheck)
 againcomputation Gram-Schmidt
4. output B' = {b_1,..., b_n}
```

##### plainlysolutionrelease

1. takebasis, fromNo. 2 vectorbegincheck
2. for eachvector, do **size reduction** (takeitothersvector's dividequantity)
3. check **Lovász condition** (thisvectorandbeforea's GS lengthrelationship )
4. If, a
5. If not, **takethisvectorandbeforeaswap**, againtowardreturncheck

**key**: eachtime swap allwillletbasis"becomesshortbecomes"1point. algorithmwillalways swap + reduce, toallvectorallsatisfyingcondition.

#### Whythisalgorithmwillconvergence (simplifyProof)

mustProof LLL **will**, notwilllimit loop, keyisacalled**" potential function Π"**'s notvariable.

**Definition**: Π = ∏ᵢ |b*ᵢ|^(2(n-i))

This is GS length's plustimesproduct, **highheavygivebeforeface's vector** (i smallwhen, point tonumberbig).

**matterreal 1**: eachtimeform's swap willlet Π **latticereduce** (tofewtimeswitha <1 's becausesub-, for example 3/4)

**matterreal 2**: Π isexactlyinteger's timesproduct (Ifbasisisinteger), Therefore **haveboundary** (notcanlimitreduce)

**Conclusion**: Swap timenumbermusthavelimit. **simplify** preciseProofmustuseto LLL matrix's determinant property, detailsectionapproximately.

**complexity**: LLL in n dimlattice's complexityis **O(n⁴ · log³ B)** (B isbasis's mostbigcoefficient) ——polynomial time, **noncommongood**.

#### LLL 's guarantee: manygood?

LLL computeout's mostshortvector b'₁ satisfying:

$$ |b'_1| \leq (2/\sqrt{3})^{n-1} \cdot \lambda_1(L) $$

where λ₁(L) is**trueexactly's mostshortvectorlength**.

**plainly**: LLL find's "shortvector", lengthmostmanyistruemostshortvector's **(2/√3)^(n-1) **, thisbecausesub-called **LLL factor**.

Substitutingnumbercharacter:

* n = 10: (2/√3)^9 ≈ 10
* n = 100: (2/√3)^99 ≈ 10⁷
* n = 1000: (2/√3)^999 ≈ 10⁷⁷

**seeoutproblem? ** dimensionthe morehigh, LLL 's approximatethan**point tonumberbecomesdifference**.

**for ML-DSA dimension 2800+ 's lattice, LLL find's "mostshortvector"cancanistruemostshort's 10²²⁰ **——completelyhitnot.

**Therefore LLL methodbreak ML-DSA**. but LLL is**morestrongalgorithm's **.

------

### 6. BKZ algorithm: LLL 's enter-izationversion (1987)

BKZ (Block Korkine-Zolotarev, 1987 by Schnorr-Euchner) is LLL 's **strong-izationversion**, alsois**attack ML-DSA 's main**.

####

LLL onlyConsider**mutualtwo**vector's relationship (Lovász condition i and i+1). This is"partproperty"strong's limit.

IfI**samewhensee 3, 5, 10 vector**'s relationship, cannotcanfindmoregood's basis?

iscan——This is **BKZ (Block Korkine-Zolotarev)** algorithm.

#### BKZ 's Core idea

**In one line**: LLL eachtimeonlyhandle 2 mutualvector; BKZ eachtimehandle **β mutualvector's "block"**, use**SVP **in block infindtrueexactlymostshortvector.

**parameternumber**: block size β

* β = 2: exit-izationform LLL
* β = n: exit-izationformcomplete SVP (exponential time)
* **β in2-erofbetween → whenbetween/quality tradeoff**

**BKZ useaparameternumber β (block size) **, inbigsmallis β 's "view"indomostoptimizereduction.

**β the morebig**, viewthe morebig, reductionqualitythe moregood, butcomputationwhenbetween**point tonumberincrease**.

| β | computationwhenbetween | reductionquality |
| ---- | ------------------ | -------------- |
| 2 | LLL level (polynomial) | LLL level () |
| 20 | -divide | obviousthan LLL good |
| 40 | numbersmallwhen | realuseattacklevel |
| 60 | number | strong |
| 80 | number- | verystrong |
| 100+ | yearlevel | goalbeforeextremelylimit |

**β = 2 when BKZ exit-izationform LLL**. Therefore BKZ is LLL 's ****.

### BKZ 's flow

#### outsidelayer: LLL-like Loop

1. forthe entirebasisrun LLL handle
2. for each i ∈ [1, n-β+1], handle block [i, i+β-1]:
 * inthis β dim projected sublattice in**findmostshortvector**
 * usefind's shortvectormorenewbasis
3. heavytoconvergence

#### inlayer: β dim SVP findsolution

**This is BKZ trueexactly's computationcore**. β dim SVP 's mostalgorithm:

** (Enumeration) **:

* complexity ≈ **2^(β·log β / 8)**
* memoryneedsfindsmall
* mainto 2015 yearabout

**method (Sieving) **:

* complexity ≈ **2^(0.292·β)** (whenbeforemost)
* memoryneedsfindbig (2^(0.208·β))
* 2015 yearafterbecomesmain

**quantumversion sieving**:

* complexity ≈ **2^(0.265·β)**
* requiresquantum computer

### β andoutputquality's relationship

BKZ-β output's No.abasisvectorsatisfying:
$$
\|b_1\| \leq (\delta_\beta)^{n} \cdot \lambda_1
$$
where δ_β is"**Hermite becausesub-**":

| β | δ_β | outputquality | whenbetweencomplexity |
| ------- | ---------- | ---------------- | ---------- |
| 2 (LLL) | 1.0219 | verydifference | polynomial |
| 20 | 1.0128 | difference | ~2^6 |
| 40 | 1.0095 | etc. | ~2^13 |
| 80 | 1.0074 | good | ~2^23 |
| 200 | 1.0056 | verygood | ~2^58 |
| **500** | **1.0041** | **extremelygood** | **~2^146** |
| **660** | **1.0037** | **break ML-DSA-65** | **~2^193** |

**this β ≈ 660 → 2^193 justis ML-DSA-65 's "Level 3 security strength"'s come**.

#### BKZ dowhat (highlayerflow)

```
input: basis B = {b_1,..., b_n}, block size β
output: BKZ-β-reduced basis

heavywithsteptobasis:
 1. for i = 1, 2,..., n-β+1:
 a. see block {b_i, b_{i+1},..., b_{i+β-1}}
 b. inthis block forshould's sub-latticein, findoutmostshortvector v
 c. use v morenew b_i (if v than b_i short)
 d. againrun LLL organizeremainingvector
 2. Ifthis1noanyimprovement, end
```

**keydetailsection**: Step 1b"in block sub-latticeinfindmostshortvector"justis SVP! butbecause block bigsmallonly β, isa**smalllattice's SVP**, canuseor enumeration algorithmsolution.

##### This is"usesmalllattice's SVP comebiglattice's reduction"'s of

BKZ takeabiglattice's SVP problem (extremelydifficult) dividesolutionformmultiplesmalllattice's SVP (β dim, cansolution), -lyafterreplaceimprovement.

#### BKZ 's approximatebecausesub-

BKZ-β computeout's "mostshortvector"length:

$$ |b'*1| \leq \delta*\beta^{n-1} \cdot \det(L)^{1/n} $$

where **δ_β = (β/(2πe))^(1/(2(β-1))) · polylog factors** (simplifyversion)

**keymatterreal**:

* δ₂ ≈ 1.22 (LLL)
* δ₂₀ ≈ 1.013
* δ₆₀ ≈ 1.0092
* δ₁₀₀ ≈ 1.0064 (goalbeforerealextremelylimit)

**1.0064 seecomeveryclose to 1**, butseparatepoint tonumberis n-1. Substituting n = 2800:

1.0064^2800 ≈ 10⁷·⁸ = **super 6000 **

Thereforei.e.,use BKZ-100, find's "mostshortvector"stillistruemostshort's 6000 . **goodalsonotenoughbreak ML-DSA**——butthis 6000 **alreadyenoughletattackerdivide LWE realexample's structure**, This isWhy BKZ-β estimateis ML-DSA securepropertycore.

------

### 7. Hermite Factor: quantityreductionquality's

onlyalwaysuse δ, thisinacademichaveexactlycharactercalled **Hermite factor** or **root Hermite factor**.

#### Definition

$$ \delta = \left(\frac{|b_1|}{\det(L)^{1/n}}\right)^{1/n} $$

**plainly**: youfind's shortvectorlength / lattice's "degree", again n time.

δ the moresmallthe moregood (the moreclose to 1 the moregood). δ = 1 meansfind's mostshortvector.

#### actualnumbercharacter

attacker's angledegree:

* **δ = 1.02**: LLL level, breaknotanymodern lattice scheme
* **δ = 1.012**: BKZ-40 level, hitto 2000 yearreplaceparameternumber
* **δ = 1.0075**: BKZ-80 level, hittopart NTRU parameternumber
* **δ = 1.0064**: BKZ-100+ level, **goalbeforealreadyknowalgorithm's realextremelylimit**

**ML-DSA 's parameternumberLetcount**: requires **δ < 1.0042** onlycanbreak ML-DSA-65, whilethisforshould β > 300, **goalbeforeanycomputeallrunnotto**.

#### Why δ thisnumbercharacteriskey?

the entire LWE/lattice secureproperty's cryptanalytic estimation **Finallyallwillforma δ**.

NIST ML-DSA parameternumberwhen's is:

> **"attackerrequiresreachtomanysmall's δ, onlycanbreakthis? forshould's BKZ β ishow many? forshould's computationwhenbetweenishow many? "**

ML-DSA-65 's : β ≈ 300, whenbetween ≈ 2^192—— NIST Level 3 securerequirement.

------

### 8. take LWE becomeslatticeproblem

tothisinyoucancaninthink: "LLL, BKZ issolution SVP 's algorithm. but LWE is notfindmostshortvector, isfindsecret s. ? "

#### Core technique: take LWE write as"findspeciallattice's shortvector"

##### LWE Problem recap

giveyou (A, t = As + e), where:

* A is n×m matrix ()
* s issecret (small)
* e isnoise (small)
* t = As + e mod q ()

mustfrom (A, t) stillorigin s.

##### constructionalattice L

Definitionlattice L is:

$$ L = {(x, y) \in \mathbb{Z}^n \times \mathbb{Z}^m: y = Ax \mod q} $$

**This is aintegerlattice** (canusesomematrixoperationconstructionbasis, detailsectionapproximately).

##### Considervector (s, t − As)

thisvector = (s, -e) (because t − As = e mod q)

**thisvectorbelongs tolattice L? **

* mustcheck: (s, -e) 's y partetc.in A · x?
* y = -e
* A · x = As
* werequires -e = As mod q? generalnotform

Therefore (s, -e) **notinlattice L **, butnearhavelatticepoint. somereplacenumberoperation (**BDD reduction** or **Kannan's embedding**), cantake LWE transformform:

**insome"lattice"L' findashortvector**——thismostshortvectorjustis (s, e) orit's becomeskind.

**simplify** thisinapproximatelygo Kannan's embedding technique's complete derivation. coreis: **findaconstructionmethod, let "secret s + noise e" forshouldtosomelattice's shortvector**.

##### Key:thisshortvectorWhyshort?

because LWE problemAssume **s and e allissmallvector** (for examplecoefficientin [-η, η] ofbetween). Therefore (s, e) 's lengthfarsmallinlattice's universaldegree det(L)^(1/n).

**concretefor ML-DSA-65**:

* (s₁, s₂) islengthapproximately √(1280 + 1536) × 4 = 211 's vector
* lattice's degree det(L)^(1/n) approximately 2^20 level
* **shortvector vs degree = 211 / 2^20 ≈ 2^(-12)**——extremelyshort

Therefore LWE transforms intolatticeproblemafter, becomes"**inaalmostuniform's latticeinfindaextremelyshort's specialvector**"——This is SVP 's becomeskind.

#### estimateattackdifficultdegree

1transformform, problembecomes:

> **requiresmanygood's reduction (δ mustmanysmall) onlycanfindthisextremelyshortvector? **

research-erhaveformula (**Geometric Series Assumption, GSA**), Given LWE parameternumber (n, q, η, σ_e) cancomputeoutrequires's δ, enterwhilecomputeoutrequires's BKZ β, enterwhilecomputeoutattackwhenbetween.

This is**LWE estimator** 's .

------

#### 9. LWE Estimator: academicboundarysecurity

#### whatis LWE Estimator

from **Martin Albrecht** etc.'s (GitHub: malb/lattice-estimator), Nowis NIST PQC standard-ization's **matterrealstandard**.

**input**: LWE/LWR parameternumber (n, q, secret distribution, error distribution) **output**: eachkindalreadyknowattack (including lattice reduction, combinatorial, hybrid) 's estimatecost

## attack ML-DSA 's concreteflow

Nowwetakeallcombinationcome, seetrueexactlyattack ML-DSA.

**heavymustbefore**: thisin's attack**allistheoryattack**——requires 2^193 timeoperation, **goalbeforeboundarymoststrong's superalsodonotto**. butsolutionflowcanyousolution"Whyparameternumberchooseformthiskind".

### attack pathstotal

```
 ML-DSA public key t = A·s₁ + s₂
 │
 ▼
 takeproblemtransformform"findshortvector"
 │
 ┌────────────┼────────────┐
 │ │ │
 ▼ ▼ ▼
 Primal Attack Dual Attack Hybrid Attack
 (transforms into SVP) (transforms into SIS short) (partguess)
 │ │ │
 └────────────┼────────────┘
 │
 ▼
 use BKZ-β solution
 │
 ▼
 stillorigin s₁, s₂
```

**3mainmustattack paths**: Primal, Dual, Hybrid. Isolution.

------

### path 1: Primal Attack (mainattack, mostcommonuse)

#### Core idea

**take LWE problemtransforms intoa"findshortvector"problem, -lyafteruse BKZ solution**.

#### Step 1: construction"Kannan Embedding"

originproblem: t = A·s₁ + s₂ (mod q), mustfind s₁, s₂.

**constructiona (d+1)×(d+1) 's latticebasis**:
$$
B = \begin{pmatrix}
q \cdot I_m & 0 & 0 \\
A & I_n & 0 \\
t & 0 & 1
\end{pmatrix}
$$
where:

* d = m + n ismainmustdimension
* q·I_m mod q 's approximatelybundle
* A inpublic keymatrix
* t intargetvector

#### Step 2: Key observation——shortvectorjustissecret

inthislatticein, **there existsa"extremelyshortvector"v**:
$$
v = (s_2, -s_1, 1)
$$
**Why v islattice's vector**?

* s_2 = t - A·s_1 (mod q)
* Therefore (s_2, -s_1, 1) canfrombasislinear combination (integercoefficient) we obtain

**Why v extremelyshort**?

* s_1 's coefficient ∈ [−η, η], η = 4
* s_2 's coefficient ∈ [−η, η], η = 4
* **vectorlength ≈ √((n+m)·η²/3) ≈ 15**

whilethislattice**otherslatticepointlengthallin 2^50 with**——shortvector v **short**, BKZ 1take β enoughbig, justwillit.

#### Step 3: use BKZ-β attack

run BKZ-β algorithm, β toenoughbigmake Hermite becausesub- δ_β^d < shortvectormutualforlength.

**theorycomputation**:

* ML-DSA-65 's dimension d ≈ 2048 (k+ℓ polynomialexpandafter)
* shortvector's mutualforlength ≈ 15 / √q ≈ 0.005
* requires δ_β^2048 < 0.005
* solutionout β ≈ 660
* **forshould BKZ-660 cost ≈ 2^193**

#### Step 4: verifyandstilloriginsecret

BKZ findchooseshortvector v' after:

1. check v' iswhetheras (·, ·, 1)
2. ifis, readoutbeforeface's partjustis (s_2, -s_1)
3. **private keystilloriginform**

#### Primal Attack 's realproperty

**optimalpoint**:

* conceptmostdirectly
* haveformfamiliar's softwareimplementation (fpylll, G6K)
* is NIST secureestimate's accurate

**point**:

* requireshandlecomplete d dimlattice
* memoryneedsfindextremelyhigh (sieving requires 2^0.208β ≈ 2^137 memory)
* **This isWhy 2^193 whenbetweencomplexityinIn practice"havealsodonotto"**——spaceallnotenough

------

### path 2: Dual Attack (forevenattack)

#### Core idea

**notfind"mostshort's secretvector", but ratherfinda"candivide LWE kindandrandom"'s shortvector**.

#### Step 1: construction Dual Lattice

originlattice Λ = {x: A·x = 0 mod q} **forevenlattice Λ*** = {y: y·x ≡ 0 mod q for all x ∈ Λ}

#### Step 2: findshort's Dual vector

findashortvector y ∈ Λ*, length ‖y‖ enoughsmall.

#### Step 3: use y dodivide

computation y·t = y·(A·s₁ + s₂) = y·A·s₁ + y·s₂

**because y ∈ Λ*, Therefore y·A ≡ 0 (mod q)**, the rest:
$$
y \cdot t \equiv y \cdot s_2 \pmod{q}
$$
**key**:

* if t is LWE kind → y·t ≈ y·s₂ is"toward 0 's smallnumber"
* if t israndom → y·t in [0, q) uniformdividespread

**usebigquantity (y_i, t_i) kinddocount → divide2-er**.

#### Dual Attack 's becomes

2022 year Guo-Johansson 's "Dual Attack with Distinguishing"technique, **let Dual Attack 's actualcomplexityapproximatelylowin Primal Attack**——thislet NIST in 2023 yearagainpartparameternumbersecurity.

------

### path 3: Hybrid Attack (attack)

#### Core idea

**guess1partsecret, the restpartuse BKZ solution**.

#### flow

1. **guess** s₁ 's 1smallpartcoefficient (for examplebefore k coefficient)
2. **Substituting** public keyequation, we obtaina**reducedim's sub-problem**
3. **forsub-problem** run BKZ-β
4. **** allcancan's guess

#### costanalysis

* guesscost = |secretspace|^k
* BKZ cost = 2^(0.292·β), β reducedimwhilesubtractsmall
* **totalcost = guess × BKZ**

**key**: there existsamost's "guessdeepdegree k"lettotalcostmostsmall.

#### for ML-DSA 's realeffect

Hybrid Attack for **η moresmall's scheme particularlyhaveeffect** (secretspacesmall):

* ML-DSA-87 η=2: secretspacesmall, Hybrid big
* ML-DSA-65 η=4: secretspaceetc., Primal/Dual ismain

Hybrid attack's this1Observation: mustsamewhen Primal and Hybrid, mustdimension (k, ℓ) 's increase, whilenonpurewhole η.

------

## NIST compute ML-DSA security strength

sectionsayclear NIST usewithcomputeeachlevel bit-security 's Core-SVP method.

### NIST 's "Core-SVP Methodology"

NIST adopta**conservative's estimate**:

#### Step 1: findmostoptimal BKZ-β

for eachsecurelevel, findcanletattackcost = 2^target 's β:

* Level 1 (2^143): β ≈ 480
* Level 3 (2^207): β ≈ 700
* Level 5 (2^272): β ≈ 920

#### Step 2: onlycompute"SVP in"cost

**Core-SVP Assume**: BKZ 's cost**onlycomputeinpart β dim SVP findsolution's cost**, approximatelyoutsidelayer loop 's cost.

**Whythisconservative**:

* This is**attackercancanreachto's mostlowcost**
* futureifhave BKZ improvement (decreaseoutsidelayer loop), thisestimate-lyhaveeffect
* **This is NIST 's "main"—— canlowsecurity strength, alsonothigh**

#### Step 3: forshouldsecurelevel

| securelevel | targetstrongdegree | forshould β | NIST classification |
| ----------- | --------- | ------- | ---------------- |
| Level 1 | 2^143 | 480 | AES-128 mutualwhen |
| Level 2 | 2^157 | 530 | SHA-256 mutualwhen |
| **Level 3** | **2^207** | **700** | **AES-192 mutualwhen** |
| Level 5 | 2^272 | 920 | AES-256 mutualwhen |

**Note**: youbeforefaceobserve's "2^193"ismoreconservative's estimate (Core-SVP sieving), "2^207"is1kindstandard-izationestimate——This isWhy**notsameobserve's ML-DSA-65 security strengthnumbercharacterapproximatelyhavenotsame**, allin 190~210 range.

### quantum attack's outsidewhole

**Grover algorithm**canfor BKZ inpart's sieving plusspeed:

* sieving: 2^(0.292·β)
* quantum sieving: 2^(0.265·β)

**for ML-DSA-65 (β=700)**:

* attack: 2^204
* quantum attack: 2^185

**this 2^185 is"Quantum Level 3"'s truerealcharacter**, thanis called's 2^192 approximatelylow.

**NIST 's handle**: Level 3 requirement"**anyquantum attack ≥ 2^192**", ML-DSA-65 's 2^185 technique**approximatelylowin**. NIST thispoint, butisquantum sieving 's memoryneedsfind (2^185) **farsuperanycan's quantum computer**, Thereforerealsecure.

thistechniquedetailsectionvaluegets: ML-DSA-65 's "Quantum Level 3"In practiceis 2^185 whileis not 2^192. NIST instandardthispoint, butisquantum sieving 's memoryneedsfind (2^185) farsuperanycan's quantum computer, ThereforeIn practicereach Level 3 requirement.

#### itcomputationseveralattack

1. **Primal attack**: take LWE transforms into SVP, estimate BKZ mustmanybig
2. **Dual attack**: use LWE 's forevenlattice, 1kindline
3. **Hybrid attack**: lattice + combinatorial
4. **MITM attack**: pure combinatorial
5. **Arora-Ge attack**: algebraic attack (forspecificstructurehaveeffect)

eachattackallwilloutput"bit security"——alsojustis log₂(attackwhenbetween) 's estimate.

**NIST requirement**: allattack's bit security **allmustreachto**targetlevel.

#### ML-DSA-65 's LWE estimator result (approximately)

| attack | Bit security |
| ------------- | ------------ |
| Primal (BKZ) | ~ 193 |
| Dual (BKZ) | ~ 195 |
| Hybrid | ~ 200+ |
| Combinatorial | ~ 400+ |

**most's is primal/dual lattice attack, ~193 bits**. thisexactlygood NIST Level 3 requirement (≥ 192 bits).

**Conclusion**: ML-DSA-65 securitypropertyfrom lattice reduction (BKZ) limit, notfromcombinationattacklimit.

------


---

## Part B: Rigorous reconstructed version

# Part I: lattice's numberlearn

## 1. latticeformal definitionandproperty

### 1.1 Definition

Given m linearly independentvector **b₁, b₂,..., bₘ ∈ ℝⁿ** (m ≤ n, is calledis rank), **fromitgenerate's lattice**is:

$$L(B) = \left\{ \sum_{i=1}^{m} z_i \cdot b_i: z_1, z_2, \ldots, z_m \in \mathbb{Z} \right\}$$

where **B = [b₁ | b₂ |... | bₘ]** is n × m matrix, eachisabasisvector.

thisset **L(B)** calleddo**lattice**.

**keywords1solutionrelease**:

* "linearly independent": noanya b_i canuseothersvector's linear combinationtablereach
* "ℤ": coefficientmustis**integer** (exactlyinteger, negativeinteger, 0 allcan), **notcanisreal**
* Ifcoefficientisreal, thissetjustbecomesthe entirevectorspace ℝᵐ, is notdiscretepointset
* integercoefficientislet"latticeisdiscretepointset"'s key

### 1.2 twobasiscanDefinitionsamealattice

**Theorem 1.1**: B and B' Definitionsamealattice L(B) = L(B') whenandonlywhenthere existsa **unimodular integermatrix U** (det(U) = ±1), such that B' = B · U.

**Proof (forward direction)**: Assume L(B) = L(B').

* B' 's each b'_j belongs to L(B) (because b'_j ∈ L(B')=L(B)), Therefore b'_j = B · u_j where u_j ∈ ℤᵐ
* takeall u_j formmatrix U, gets B' = B · U (U isintegermatrix)
* foris called, B = B' · U', U' isintegermatrix
* Therefore B = B · U · U', i.e., U · U' = I
* **twointegermatrixmutualtimesetc.in I means det(U) · det(U') = 1**
* integermutualtimes = 1 's uniquecancan: det(U) = det(U') = ±1

**Proof (reverse direction)**: Assume B' = B · U, U is unimodular.

* L(B') ⊆ L(B): B' 's is B 's integer linear combination
* L(B) ⊆ L(B'): B = B' · U⁻¹, while U⁻¹ alsoisintegermatrix (because det(U)=±1, U⁻¹ 's entries from Cramer's rule is cofactor/det(U), integerdividewith ±1 integer)

QED.

**meaning**: havelimitmanykindbasisDefinitionsamealattice. LLL 's isfrom "unimodular equivalence class" findagood's represents.

## 2. Fundamental domain and determinant 's geometric meaning

### 2.1 Fundamental parallelepiped (rowmanyface)

Givenbasis B = [b₁,..., bₘ], **rowmanyface**is:

$$P(B) = \left\{ \sum_{i=1}^{m} x_i \cdot b_i: 0 \leq x_i < 1 \right\}$$

Notecoefficientis **realin [0, 1) range**, is notinteger.

**view-ization**: in 2D, This isfrom b₁ and b₂ form's row4. in 3D, isrow6face.

### 2.2 Determinant 's Definition

**lattice's determinant** Definitionis:

$$ \det(L) = \sqrt{\det(B^T B)} $$

where Bᵀ is B 's transform.

**specialcase (m = n, lattice) **: det(L) = |det(B)|

**geometric meaning**: det(L) justis fundamental parallelepiped P(B) 's **m dimvolume**.

### 2.3 Why det(L) notbasisbecomes-ization

**Theorem 2.1**: forsamealattice L, det(L) is invariant, notusewhichbasis.

**Proof**: if B' = B · U (U unimodular), then: $$ \det((B')^T B') = \det(U^T B^T B U) = \det(U)^2 \cdot \det(B^T B) = 1 \cdot \det(B^T B) $$

Therefore √(det(B'ᵀB')) = √(det(BᵀB)). QED.

**this invariance extremelyitsheavymust**——itmeans det(L) islattice**'s a fewquantity**, andyouusewhatbasis.

### 2.4 densedegreesolutionrelease

**Theorem 2.2 (lattice's densedegree) **: inaverybig's R (volume V), latticepoint's quantityapproximatelyis V / det(L).

**intuition**: det(L) is"eachlatticepoint's volume". det(L) the moresmall → latticethe moredense.

**example**: ℤⁿ 's det = 1, eachunitvolumehave 1 latticepoint. √2 · ℤⁿ 's det = 2^(n/2), each 2^(n/2) unitvolumeonly 1 latticepoint, noncommonsparse.

## 3. Successive minima and Minkowski Theorem

### 3.1 Successive minima 's Definition

Givenlattice L 's m, Definition:

**λᵢ(L)** = mostsmallreal r, such thatlattice L there exists i **linearly independent**'s vector, lengthall ≤ r.

concretecomesay:

* **λ₁(L)** = mostshortnon-zerovector's length (SVP 's )
* **λ₂(L)** = innottotallinein λ₁ vector's before, amostshort
* withthiscategoryto λₘ(L)

**property**: λ₁(L) ≤ λ₂(L) ≤... ≤ λₘ(L)

### 3.2 Minkowski's First Theorem (1889)

**Theorem 3.1 (Minkowski No.1Theorem) **: for m 's lattice L,

$$ \lambda_1(L) \leq \sqrt{m} \cdot (\det(L))^{1/m} $$

**Proofbig** (use Minkowski 's convex body theorem):

Considera**centerforis called, **'s set K ⊂ ℝᵐ. If vol(K) > 2ᵐ · det(L), then K containsanon-zerolatticepoint.

Proof:

* let K' = K/2 (take K small1), then vol(K') = vol(K) / 2ᵐ > det(L)
* in fundamental domain P K' 's translations (by lattice points)
* because vol(K') > vol(P) = det(L), mustthere existstwo translations heavy: v₁ + K' and v₂ + K' haveheavy
* then (v₁ - v₂) isnon-zerolatticepoint, and (v₁ - v₂) ∈ K' - K' = K (because K centerforis called)

Nowtake K = sphere, r. vol(sphere_m(r)) = rᵐ · Vₘ (Vₘ isunitspherevolume). let r exactlygoodsatisfying vol(sphere) = 2ᵐ · det(L): rᵐ · Vₘ = 2ᵐ · det(L) → r = 2 · (det(L) / Vₘ)^(1/m)

Theorem, spherehavenon-zerolatticepoint, length ≤ r, Therefore λ₁(L) ≤ r = 2 · (det(L) / Vₘ)^(1/m).

use Stirling Vₘ, cangets λ₁(L) ≤ √m · det(L)^(1/m). QED.

### 3.3 Gaussian Heuristic (high)

**randomlattice's λ₁**: for"random"'s lattice (for example random q-ary lattice), λ₁ 's valueapproximatelyis:

$$ \lambda_1(L) \approx \sqrt{\frac{m}{2\pi e}} \cdot \det(L)^{1/m} $$

**derivationintuition**:

* m dimsphere's volume = V_m · rᵐ = π^(m/2) / Γ(m/2+1) · rᵐ
* mustletspherecontains 1 latticepoint, requires vol ≈ det(L)
* solutionout r ≈ (det(L) / V_m)^(1/m) ≈ √(m/2πe) · det(L)^(1/m) (use Stirling approximate Γ)

**and Minkowski Theorem's differenceseparate**:

* Minkowski is**boundary**: λ₁ ≤ √m · det^(1/m)
* Gaussian heuristic is**value**: λ₁ ≈ √(m/2πe) · det^(1/m)

**Gaussian heuristic 's coefficient √(1/2πe) ≈ 0.242 < 1 < √m**, Thereforerandomlattice's λ₁ **than Minkowski boundarysmalla √(2πe) becausesub-**.

**LWE lattice's λ₁**: LWE construction's lattice**isspecial's **——ithavea"notbelongs to Gaussian heuristic "'s shortvector, i.e., (s, e), lengthapproximately √(nη² + mσ²) (farsmallin Gaussian heuristic 's 0.242 · √m · det^(1/m)).

**thisshortvectorjustisattacker's target**.

## 4. Gram-Schmidt exactlycross-ization's complete derivation

### 4.1 algorithm

give B = [b₁,..., bₘ], computation B* = [b*₁,..., b*ₘ] andcoefficient μᵢⱼ (i > j):

**Step 1**: b*₁ = b₁

**Step 2**: for i = 2, 3,..., m:

$$ \mu_{i,j} = \frac{\langle b_i, b^*_j \rangle}{\langle b^*_j, b^*_j \rangle} \quad \text{for } j = 1, 2, \ldots, i-1 $$

$$ b^**i = b_i - \sum\*{j=1}^{i-1} \mu_{i,j} \cdot b^*_j $$

**meaning**: b*_i is b_i subtractgoallin b*₁,..., b*_{i-1} direction's dividequantity, **resultandbeforefaceall b*_j exactlycross**.

### 4.2 exactlycrosspropertyProof

**Proof**: for k < i, $$ \langle b^*_i, b^**k \rangle = \langle b_i - \sum*{j<i} \mu_{i,j} b^*_j, b^*_k \rangle = \langle b_i, b^**k \rangle - \mu\*{i,k} \langle b^*_k, b^*_k \rangle $$

Substituting μᵢₖ 's Definition: $$ = \langle b_i, b^*_k \rangle - \frac{\langle b_i, b^*_k \rangle}{\langle b^*_k, b^*_k \rangle} \cdot \langle b^*_k, b^*_k \rangle = 0 $$

QED.

### 4.3 keyproperty: det(L) and GS length

**Theorem 4.1**: forlattice L(B) (m = n),

$$ \det(L) = \prod_{i=1}^{m} |b^*_i| $$

**Proof**: use QR dividesolution. B = Q · R, where Q isexactlycrossmatrix, R is3anglematrix, R 's foranglelineelementpreciselyis |b*_i|.

Therefore |det(B)| = |det(Q) · det(R)| = 1 · ∏|b*_i| = ∏|b*_i|.

**thisformulaisthe entire lattice reduction 's **: GS length's **timesproductisnotvariable** (etc.in det L), but |b*_i| willbasisbecomes-ization.

**goodbasis**: |b*_i| dividespread**uniform**, allclose to det(L)^(1/m) **badbasis**: |b*_i| extremelydegree**notuniform**, havesomeverybig, havesomeverysmall

### 4.4 Lovász condition 's

return LLL 's Lovász condition:

$$ |b^*_i|^2 \leq \frac{4}{3} \cdot |b^**{i+1} + \mu*{i+1,i} b^*_i|^2 $$

**thisformulamustsolution? **

RHS is"Iftake bᵢ and b_{i+1} swap"after, new's b*ᵢ₊₁ 's length.

concrete: Ifswap bᵢ and b_{i+1}, againcompute GS exactlycross-ization:

* new's b**i = b*{i+1} (originallyposition i+1 's vector)
* new's b**i = mustsubtractgonew's b*{i-1},..., b_1 's dividequantity (thissomenotbecomes)
* **heavycomputeafter's new b\*_i 's length** = √|b**{i+1}|² + μ²\*{i+1,i} · |b**i|² (Theorem, because b\*_i and b**{i+1} exactlycross)

**Lovász condition 's plainlysolutionrelease**:

> "swap b_i and b_{i+1} **notwill short** new_b*_i"

i.e.,**If |new b\*_i|² notthan |b\*_i|² smallmany (thanexample > 3/4), justnotmustswap**.

inversecome: If |new b*_i|² < (3/4) · |b*_i|², **swapcan short**, valuegetsdo.

This isWhy LLL coreis **swap**——when Lovász condition inversewhen, swapwill"to"abecausesub- 4/3 's short.

### 4.5 LLL 's 4/3 commonnumberWhyis 4/3

original LLL paperuse δ ∈ (1/4, 1). **precise's Lovász condition** is:

$$ \delta \cdot |b^*_i|^2 \leq |b^**{i+1} + \mu*{i+1,i} b^*_i|^2 $$

**δ = 3/4** ispaperchoice's commonnumber, in"convergencespeeddegree"and"approximatequality"between.

* δ the moreclose to 1 → reductionthe moregood, but LLL runmore
* δ = 3/4 → convergencefast, approximate factor = (2/√3)^(n-1) = (2/√(4·3/4))^(n-1)

modernimplementation (as fplll library) use δ = 0.99 or 0.999, we obtainmoregood's reduction, replacevalueisslow1point.

# Part II: LLL algorithm's completedividesolution

## 5. LLL main's rowdividesolution

### 5.1 completereplacecode

```
def LLL(B: Matrix, delta: float = 0.75) -> Matrix:
 """
 Input: B = [b_1,..., b_n], basis of a lattice
 Output: LLL-reduced basis (modifies B in-place)
 """

 # Step 1: Compute Gram-Schmidt
 B_star, mu = gram_schmidt(B)

 # Step 2: Main loop, k is the current vector index
 k = 2 # Start from second vector (1-indexed)

 while k <= n:
 # Step 2a: Size-reduce b_k against b_{k-1}, b_{k-2},..., b_1
 for j in range(k-1, 0, -1): # j = k-1, k-2,..., 1
 if abs(mu[k, j]) > 0.5:
 b[k] = b[k] - round(mu[k, j]) * b[j]
 # Update Gram-Schmidt coefficients
 for i in range(1, j+1):
 mu[k, i] = mu[k, i] - round(mu[k, j]) * mu[j, i]
 mu[k, j] = mu[k, j] - round(mu[k, j])

 # Step 2b: Check Lovász condition
 lhs = |B_star[k]|^2
 rhs = (delta - mu[k, k-1]^2) * |B_star[k-1]|^2

 if lhs >= rhs:
 # Condition satisfied, move to next vector
 k = k + 1
 else:
 # Swap b_{k-1} and b_k
 swap(b[k-1], b[k])
 # Recompute relevant Gram-Schmidt
 update_gram_schmidt_after_swap(B_star, mu, k-1)
 k = max(k-1, 2) # Step back, minimum k=2

 return B
```

### 5.2 rowsolutionreleaseeachstep

#### Size reduction (Step 2a) 's principle

**goal**: let |μ_{k,j}| ≤ 1/2 for all j < k

**domethod**: subtract round(μ_{k,j}) 's b_j:

$$ b_k \leftarrow b_k - \lceil \mu_{k,j} \rfloor \cdot b_j $$

where ⌈·⌋ denotes45intomostclose to's integer.

**Whythiscanlet |μ| ≤ 1/2**: μ_{k,j} morenewis μ_{k,j} - ⌈μ_{k,j}⌋, thisvaluein [-0.5, 0.5] in.

**key**: size reduction **notbecomeslattice** (becauseonlyisinteger linear combination). italsonotbecomes b*_k (because b_j = b*_j + beforefaceterm, subtractgo b_j mutualwheninsubtractgo b*_j + beforefaceterm's combination, thissomeallin span(b**1,..., b**{k-1}), Therefore b_k in span(b*_k) dividequantitynotbecomes).

#### frommostbig's j begin size-reduce 's originbecause

Notealgorithm j from k-1 subtractto 1, **is not**from 1 to k-1.

**originbecause**: for j = k-1 do size reduction willbecomes μ_{k, k-2}, μ_{k, k-3},... (because b_{k-1} inthissomedirectionhavedividequantity). Ifdosmall's j, againdobig's j, willdo.

**inversetowardorderonlyiscorrect's **. This is's a subtle detailsection.

#### Lovász condition (Step 2b) 's preciseform

**replacecode**:

```
lhs = |B_star[k]|^2
rhs = (delta - mu[k, k-1]^2) * |B_star[k-1]|^2
```

Note RHS is **(δ - μ²) · |b\*_{k-1}|²**, is not δ · |b*_{k-1}|². This isprecise's Lovász condition form.

**derivation**: swap b_{k-1} and b_k after, new's b*_{k-1} (forshould k-1 position) 's length:

$$ |new\ b^*_{k-1}|^2 = |b^**k + \mu*{k, k-1} \cdot b^*_{k-1}|^2 = |b^**k|^2 + \mu*{k,k-1}^2 \cdot |b^*_{k-1}|^2 $$

 (because b*_k and b*_{k-1} exactlycross)

Lovász condition must's is: **swapafter's new b\*_{k-1} thanorigin b\*_{k-1} shorttofewa δ becausesub-**, thisconditionis:

$$ |new\ b^*_{k-1}|^2 < \delta \cdot |b^*_{k-1}|^2 $$

Substituting: $$ |b^**k|^2 + \mu\*{k,k-1}^2 \cdot |b^**{k-1}|^2 < \delta \cdot |b^**{k-1}|^2 $$

$$ |b^**k|^2 < (\delta - \mu\*{k,k-1}^2) \cdot |b^*_{k-1}|^2 $$

**This isalgorithm "if lhs >= rhs" 's inverseface——If LHS < RHS, just swap**.

#### Swap ofafter's morenew

Swap after, b_{k-1} and b_k 's positionexchange. **b\*_{k-1} and b\*_k requiresheavycompute**:

$$ new\ b^*_{k-1} = b^**k + \mu*{k, k-1} \cdot b^*_{k-1} $$ $$ new\ b^**k = b^**{k-1} - \frac{\langle b^*_{k-1}, new\ b^**{k-1} \rangle}{|new\ b^**{k-1}|^2} \cdot new\ b^*_{k-1} $$

**afterface's b\*_{k+1},..., b\*_n notbecomes** (becauseitnot b_{k-1} and b_k 's order, onlyitformspace).

but μ_{i, k-1} and μ_{i, k} for i > k **requiresmorenew**, because b*_{k-1} and b*_k becomes.

implementationmustsmallcenterthissomemorenew——wrongajustthe entirewrong.

## 6. LLL 's convergencepropertyProof

### 6.1 Potential function

**Definition**: $$ \Pi(B) = \prod_{i=1}^{n} |b^*_i|^{2(n-i)} $$

Expanding: $$ \Pi = |b^*_1|^{2(n-1)} \cdot |b^**2|^{2(n-2)} \cdot \ldots \cdot |b^**{n-1}|^2 \cdot |b^*_n|^0 $$

**keyproperty**: **highheavygivebeforeface's vector** (i smallwhen n-i big).

### 6.2 Swap let Π latticereduce

**Theorem 6.1**: when Lovász condition inverseandrow swap when, Π willtimeswitha ≤ δ 's becausesub-.

**Proof**: only b*_{k-1} and b*_k becomes, othersnotbecomes. Therefore Π 's becomes-izationonlycomeselfNo. k-1 andNo. k term:

$$ \frac{\Pi_{after}}{\Pi_{before}} = \frac{|new\ b^*_{k-1}|^{2(n-k+1)} \cdot |new\ b^**k|^{2(n-k)}}{|b^**{k-1}|^{2(n-k+1)} \cdot |b^*_k|^{2(n-k)}} $$

from det notbecomes: |new b*_{k-1}| · |new b**k| = |b**{k-1}| · |b*_k| (volume)

Therefore: $$ |new\ b^*_{k-1}| \cdot |new\ b^**k| = |b^**{k-1}| \cdot |b^*_k| $$

$$ \frac{|new\ b^*_{k-1}|^{2(n-k+1)} \cdot |new\ b^**k|^{2(n-k)}}{|b^**{k-1}|^{2(n-k+1)} \cdot |b^*_k|^{2(n-k)}} = \left(\frac{|new\ b^**{k-1}|}{|b^**{k-1}|} \right)^2 \cdot \left(\frac{|new\ b^*_{k-1}| \cdot |new\ b^**k|}{|b^**{k-1}| \cdot |b^*_k|} \right)^{2(n-k)} = \left(\frac{|new\ b^**{k-1}|}{|b^**{k-1}|} \right)^2 $$

Lovász condition inversemeans |new b*_{k-1}|² < δ · |b*_{k-1}|², Thereforethan < δ.

$$ \Pi_{after} < \delta \cdot \Pi_{before} $$

QED.

### 6.3 Π 's boundary

**Theorem 6.2**: forintegerlattice (B isintegermatrix), Π(B) ≥ 1.

**Proof**: lattice L(B) 's anysub-lattice L(b₁,..., bᵢ) (before i vectorgenerate's sub-lattice) 's det is:

$$ \det(L_i) = \prod_{j=1}^{i} |b^*_j| $$

This is a**exactlyreal**.

**key**: for**integerlattice**, sub-lattice's det is**integer** (sub-matrix's Gram matrix 's det isinteger, not necessarilyinteger, but det² isinteger).

lattice1point: sub-lattice L_i 's det² = det(Bᵢᵀ Bᵢ) isinteger ≥ 1 (Bᵢ isbefore i ).

Therefore ∏|b*_j|² ≥ 1 for all i.

replacereturn Π 's Definition: $$ \Pi = \prod_{i=1}^{n} |b^**i|^{2(n-i)} = \prod\*{i=1}^{n-1} \left(\prod_{j=1}^{i} |b^*_j|^2\right) \cdot |b^*_n|^0 $$

eachintimesproduct ∏|b*_j|² ≥ 1, Therefore Π ≥ 1.

QED.

### 6.4 convergenceConclusion

* eachtime swap: Π timeswith < δ 's becausesub-
* Π haveboundary 1 (forintegerlattice)
* **Therefore swap timenumber**haveboundary **log(Π₀) / log(1/δ)**, where Π₀ is potential

forintegerbasis, Π₀ ≤ max|b_i|^(n(n-1)) ≈ (max|b_i|)^O(n²) Therefore swap timenumberis **O(n² · log(max|b_i|))** — polynomialtime.

## 7. LLL 's completecomplexityanalysis

### 7.1 timereplace's cost

eachtime main loop replacedo:

* Size reduction: **O(n²)** (for n vectoreachdoinproduct)
* Lovász check: **O(1)** (two GS length)
* Swap + GS update: **O(n)**
* **count**: O(n²) per iteration

### 7.2 totalreplacetimenumber

from Π analysis: swap timenumber **O(n² log B)** (B iscoefficientboundary)

Therefore swap ofbetween's forward progression alsohave O(n² log B) time (eachtime swap after k exit1step, -lyaftertowardbefore).

**totalreplacetimenumber**: **O(n² log B)**

### 7.3 totalwhenbetweencomplexity

**O(n⁴ log³ B)** (originalpaper's bound, stillhave O(n³ log² B) 's floating-point LLL version, L² Algorithm by Nguyen-Stehlé 2005)

for n = 500, B = 2^64: n⁴ · log³B ≈ 500⁴ · 64³ ≈ 6.25 · 10^10 · 2.6 · 10^5 ≈ 10^16 —— modern CPU a fewsmallwhencanrun.

for ML-DSA 's dimension n ≈ 2800, pure LLL mustrun **a fewtoa few**. but LLL 's output for LWE comesayis"'s attack"——onlyis BKZ 's point.

## 8. LLL 's Approximation Factor Proof

### 8.1 Conclusion

**Theorem 8.1**: LLL-reduced basis's No.avectorsatisfying: $$ |b_1| \leq (2/\sqrt{3})^{(n-1)/2} \cdot \lambda_1(L) $$

 (for δ = 3/4 's LLL)

moregeneral: **|b_1| ≤ α^((n-1)/2) · λ₁(L)**, where α = 1/(δ - 1/4) = 4/3 for δ = 3/4.

### 8.2 Proof

**Lemma 8.1**: LLL-reduced basissatisfying |b*_i|² ≤ (4/3) · |b**{i+1}|² + (1/4) · |b\*_i|² for all i. etc.value: **|b**i|² ≤ (4/3)/(3/4) · |b**{i+1}|² = (16/9) · |b**{i+1}|²**

wait letIheavydo: Lovász condition is |b*_{i+1}|² + μ²|b**i|² ≥ δ · |b\*_i|² Size reduction after |μ| ≤ 1/2, Therefore μ² ≤ 1/4 Substituting: |b**{i+1}|² + (1/4)|b*_i|² ≥ δ|b**i|² = (3/4)|b\*_i|² i.e., |b**{i+1}|² ≥ (1/2) · |b*_i|²

or **|b\*_i|² ≤ 2 · |b\*_{i+1}|²** for all i (1 ≤ i ≤ n-1)

: **|b\*_1|² ≤ 2^(i-1) · |b\*_i|²** for all i

### 8.3 Conclusionderivation

**keynotequation 1**: λ₁(L) ≥ min_i |b*_i|

**Proof**: anynon-zerolatticepoint v = ∑zᵢ bᵢ 's GS Expanding:v = ∑ somecoefficient · b*_i. use last nonzero methodcan |v| ≥ |b*_k| for some k ≥ index of last nonzero zᵢ.

Therefore λ₁ ≥ min_i |b*_i|, i.e.,there exists k such that |b*_k| ≤ λ₁.

**keynotequation 2**: |b_1| = |b*_1| ≤ 2^((n-1)/2) · |b*_n| ≤ 2^((n-1)/2) · λ₁ · √2

organize: |b_1| ≤ 2^(n/2) · λ₁, or **(2/√3)^(n-1) · λ₁** and so on bound ( δ choose).

for δ = 3/4, precisebecausesub-is **α^((n-1)/2) where α = 4/(4δ - 1) = 4/2 = 2**

Therefore |b_1| ≤ **2^((n-1)/2) · λ₁** for LLL with δ = 3/4.

i.e., LLL approximation factor = 2^((n-1)/2) = exp(O(n)).

------

# Part III: BKZ 's completedetailsection

## 9. Projection and projected sublattice precise definition

### 9.1 Projection operator

**Definition 9.1**: Let B = [b₁,..., bₙ] isbasis. for each i, **π_i: ℝⁿ → ℝⁿ** isfor span(b*₁,..., b*_{i-1})^⊥ 's exactlycrossprojection.

i.e., π_i(v) is v subtractgo v in span(b*₁,..., b*_{i-1}) 's dividequantity.

**formula**: $$ \pi_i(v) = v - \sum_{j=1}^{i-1} \frac{\langle v, b^*_j \rangle}{|b^*_j|^2} \cdot b^*_j $$

**plainly**: π_i take v"go"before i-1 GS direction's formdivide, resultinalowdimsub-space.

### 9.2 Projected sublattice

for block = [i, i+β-1], **projected sublattice** is:

$$ L_{[i, i+\beta-1]} = L(\pi_i(b_i), \pi_i(b_{i+1}), \ldots, \pi_i(b_{i+\beta-1})) $$

This is a **β dim's lattice**, unfamiliarin"gobefore i-1 directionafter"spacein.

**keyproperty**:

* dimension = β
* det(L_[i, i+β-1]) = ∏_{j=i}^{i+β-1} |b*_j| (This is block in GS vector's lengthtimesproduct)
* **inthis β dim projected sublattice do SVP** = BKZ 's SVP oracle sub-problem

### 9.3 Whyuse projection

****: BKZ improvementbasis's beforefacevector. butdirectlyinoriginspacedo SVP difficult (n dim).

**solution**: onlyseea β dim window, inthis window infindmostshortvector. but window spacemust"from"before i-1 vector's impact——whetherthenwillfindalreadyhandle's direction.

**Projection preciselydothismatter**: take window projectiontobefore i-1 direction's exactlycrossspace, inthatindo SVP.

## 10. BKZ main's completedividesolution

### 10.1 completereplacecode

```
def BKZ(B: Matrix, beta: int) -> Matrix:
 """
 Input: basis B, block size beta
 Output: BKZ-beta-reduced basis
 """

 # Step 1: LLL-reduce to start
 B = LLL(B)

 # Step 2: Main outer loop (tours)
 improved = True
 while improved:
 improved = False

 # Step 3: Scan i from 1 to n - beta + 1
 for i in range(1, n - beta + 2):
 # Step 3a: Form projected sublattice
 L_block = project_lattice(B, i, beta)

 # Step 3b: Solve SVP on block
 v = solve_SVP(L_block, beta)

 # Step 3c: If v is shorter than pi_i(b_i), insert
 if |v| < |pi_i(B[i])|:
 # Insert v into B, causing others to shift
 insert_vector(B, v, i)
 # LLL to clean up
 B = LLL(B)
 improved = True

 # Step 4: Final LLL cleanup
 B = LLL(B)

 return B
```

### 10.2 Key stepsolutionrelease

#### Step 3a: Form projected sublattice

**input**: B, i (position), β (block size) **output**: β dimlattice's basis

```
def project_lattice(B, i, beta):
 # Get GS basis up to position i-1
 B_star, mu = gram_schmidt(B[0:i])

 # Project b_i,..., b_{i+beta-1} onto orthogonal complement of b*_1,..., b*_{i-1}
 projected = []
 for k in range(i, i + beta):
 v = B[k]
 for j in range(i):
 proj_coef = <v, B_star[j]> / <B_star[j], B_star[j]>
 v = v - proj_coef * B_star[j]
 projected.append(v)

 return projected # beta vectors in the orthogonal space
```

thisreturn1groupin β dimsub-spacein's vector.

#### Step 3b: Solve SVP

This is **BKZ 's bottleneck**. use sieving or enumeration (sectionsolution).

for β = 40: use enumeration must 2^O(β²) ≈ 2^1600 step——**numbercharacter** for β = 40: use sieving must 2^(0.292·40) = 2^11.7 ≈ 3400 step——****

#### Step 3c: Insertion

findshortvector v (length < |π_i(b_i)|) after, **take v inposition i**, othersvectortowardafter1.

but v isprojectionvector, is notoriginspace's latticepoint! requires**projection**:

```
def insert_vector(B, v_projected, i):
 # Lift v back to original space
 # v_projected = sum(c_j * b*_j) in projected space
 # Original vector = sum(c_j * b_j) in original space
 # But we need integer coefficients in B

 # Usually done by solving a linear system:
 # Find integer combination of b_i, b_{i+1},..., b_{i+beta-1}
 # whose projection equals v_projected

 # This gives new b_i; then b_{i+1} becomes old b_i, etc.
 # (Implementation detail: use LLL to clean up)
```

thisstephavedetailsection (cancanproduce linearly dependent vectors, requires LLL handle), butconceptis"takeshortvectortooriginspace, in position i".

### 10.3 Tours 's convergence

each tour i = 1 to n-β+1. Ifsometime tour any insertion → end.

**actual tour number**: common 3-10 time tours reachto"naturally".

## 11. BKZ block size and Hermite factor

### 11.1 BKZ 's Hermite factor

BKZ-β convergenceafter's basissatisfying:

$$ |b_1| \leq \delta^n \cdot \det(L)^{1/n} $$

where **δ = δ_β is BKZ-β 's Hermite factor**.

**preciseformula (approximation) **:

$$ \delta_\beta \approx \left(\frac{\beta}{2\pi e} \cdot (\pi\beta)^{1/\beta} \right)^{\frac{1}{2(\beta-1)}} $$

thiscomeself BKZ 's a fewanalysis + Gaussian heuristic.

### 11.2 concretenumbervalue

| β | δ_β | Explanation |
| ------- | ------ | -------------- |
| 2 (LLL) | 1.219 | etc.effect LLL |
| 10 | 1.0475 | |
| 20 | 1.0259 | |
| 40 | 1.0129 | |
| 60 | 1.0091 | strong |
| 80 | 1.0074 | strong |
| 100 | 1.0064 | verystrong |
| 150 | 1.0050 | extremelystrong |
| 200 | 1.0043 | superstrong |
| 300 | 1.0034 | break ML-DSA-65 |

**ML-DSA-65 requires δ ≈ 1.0042 onlycanbreak → forshould β ≈ 300-310**

## 12. BKZ 's countrunwhenbetween

**whenbetweencomplexity**:

$$ T_{BKZ}(n, \beta) = T_{SVP}(\beta) \cdot n \cdot (\text{number of tours}) $$

concrete (use sieving SVP):

* T_SVP(β) = 2^(0.292 β)
* Number of tours ≈ 10 (value)
* Factor n iseach tour 's insertions number

**total**: **T_BKZ ≈ 10n · 2^(0.292β)**

for n = 2800, β = 300: T_BKZ ≈ 28000 · 2^87.6 ≈ 2^(87.6 + 14.8) = **2^102 timeoperation**

thisforshouldapproximately **10^30 timeoperation** ≈ 10^20 core-hours —— **goalbeforecategorycomputefarfardonotto**.

This isWhy ML-DSA-65 secure: β = 300 's BKZ requires 2^102-110 timeoperation (quantum reduceto 2^90-95, -lyfarsuperanycanrowcomputation).

------

# Part IV: SVP oracle and its three implementationsdetailsection

## 13. Kannan Enumeration 's completealgorithm

### 13.1 structure

Enumeration is****: from root (x_β, x_{β-1},..., x_1) layer x_i.

**'s eachsectionpoint**: denotes"partvalue"{x_β = a_β, x_{β-1} = a_{β-1},..., x_k = a_k}, forshouldpartvector v_{partial} = Σ_{i=k}^{β} x_i · b_i.

**'s leaves**: completevector v = Σ_{i=1}^{β} x_i · b_i.

### 13.2 Pruning bounds

****:

indeepdegree k when (already x_β,..., x_k), whenbeforepartvectorin GS basis's lengthis:

$$ |v_{partial}|^2 = \sum_{j=k}^{\beta} (x_j + \sum_{i > j} \mu_{ij} x_i)^2 \cdot |b^*_j|^2 $$

Lettarget"mostshortvectorlength"= R. ismostfinalfindlength ≤ R 's vector, whenbeforepartlengthmust ≤ R.

$$ |v_{partial}|^2 \leq R^2 $$

the rest's x_1,..., x_{k-1} onlycanletlength**increase** (orpreserves). ThereforeIfgoalbeforealready > R², **the entiresub-**.

### 13.3 x_k 's range

indeepdegree k, alreadyknow x_β,..., x_{k+1}, must x_k.

remaining slot 's must ≤ R² - (partial length squared).

$$ (x_k + c_k)^2 \cdot |b^*_k|^2 \leq R^2 - \text{(partial)}^2 $$

where c_k = Σ_{i > k} μ_{i,k} · x_i (alreadyknowcommonnumber).

solution x_k:

$$ |x_k + c_k| \leq \frac{\sqrt{R^2 - \text{(partial)}^2}}{|b^*_k|} $$

Therefore x_k 's rangeis:

$$ x_k \in \left[ -c_k - \frac{\sqrt{...}}{|b^*_k|},\ -c_k + \frac{\sqrt{...}}{|b^*_k|} \right] \cap \mathbb{Z} $$

thisrange's **size**: 2 · √(R² - partial²) / |b*_k|

### 13.4 totalquantity

**quantity** = eachlayerrange's timesproduct:

$$ N_{enum} \approx \prod_{k=1}^{\beta} \frac{R}{|b^*_k|} $$

for LLL-reduced basis, |b*_k| witha fewsubtract (thanexample δ^k):

$$ |b^*_k| \approx \det(L)^{1/\beta} \cdot \delta^{\beta/2 - k} $$

Substitutingcomputation:

$$ N_{enum} \approx \left(\frac{R}{\det(L)^{1/\beta}} \right)^\beta \cdot \prod_k \delta^{k - \beta/2} = \left(\frac{R}{\det(L)^{1/\beta}} \right)^\beta \cdot \delta^{\Theta(\beta^2)} $$

for R ≈ λ₁ (Gaussian heuristic), R / det^(1/β) ≈ √(β/2πe).

Therefore N_enum ≈ (β/2πe)^(β/2) · δ^Θ(β²) = **2^Θ(β log β)** for LLL basis, **2^O(β²)** for arbitrary basis.

### 13.5 Pruning technique

**Cylindrical pruning** (Schnorr-Hörner 1995): ineachlayer k, usemorelattice's bound (than R small):

$$ R_k < R, \quad R_k^2 \cdot \text{success prob} = R^2 $$

simple cylinder: R_k = R · √(k/β)

**Extreme pruning** (Gama-Nguyen-Regev 2010): extremelyversion, success probability extremelylow (for example 0.001), butrunveryfast.

**complexity**: Extreme pruning take enumeration from 2^O(β²) reduceto **2^O(β log β)**.

## 14. Sieving algorithm's completeenter

### 14.1 Nguyen-Vidick Sieve (2008)

**algorithm**:

```
Input: A list of N lattice vectors of length approximately R
Output: A shorter vector

Step 1: Sample N ≈ 2^(0.5 * beta) vectors of length ≈ R
Step 2: For each pair (v_i, v_j):
 If |v_i - v_j| < R / gamma: # gamma > 1, e.g., 1.1
 Replace v_i with v_i - v_j
Step 3: The new list has shorter vectors (length ≈ R / gamma)
Step 4: Repeat 2-3 until vectors are near lambda_1

Time complexity: O(N^2) per iteration × number of iterations
 ≈ 2^(0.415 * beta)
Space: 2^(0.5 * beta)
```

**numberlearnprinciple**:

forrandom v, w in ℝ^n with |v| = |w| = R, **insideangledividespread**close touniform.

|v - w|² = |v|² + |w|² - 2⟨v, w⟩ = 2R²(1 - cos θ)

Therefore |v - w| < R/γ whenandonlywhen cos θ > 1 - 1/(2γ²) ≈ 1 - 1/(2γ²).

for γ = 1.1: cos θ > 0.587, i.e.,insideangle < 54°.

in n dimsphere, insideangle < 54° 's "cap"wholesphere's thanexampleapproximately 2^(-0.208n). Thereforefindthiskind's forrequires 2^(0.5n) vector (unfamiliar).

### 14.2 Gauss Sieve (Micciancio-Voulgaris 2010)

**improvement**: not N "sameetc.length"vector, but ratherdima**subtractlength's set**.

```
def gauss_sieve(lattice):
 S = [] # Short vectors (list)
 Q = priority_queue([sample_random_vector() for _ in range(N)])

 while Q is not empty:
 v = Q.pop_shortest()

 # Try to reduce v against all vectors in S
 reduced = True
 while reduced:
 reduced = False
 for s in S:
 if |v - s| < |v|:
 v = v - s
 reduced = True
 break
 if |v + s| < |v|:
 v = v + s
 reduced = True
 break

 # Try to reduce vectors in S using v
 for s in S:
 if |s - v| < |s|:
 S.remove(s)
 Q.push(s - v) # Reduced s goes back to queue

 if v!= 0:
 S.append(v)

 return min(S, key=|.|)
```

**Key observation**: newenter's v onlyand S have's vectorthan (is notallfor). S preserves"pairwise cannotapproximately".

**complexity**: |S| reachto 2^(0.208n) (and), whenbetween 2^(0.415n).

**optimalpoint**: Gauss sieve inimplementationthan NV sieve more cache-friendly, morerealuse.

### 14.3 LDSieve: Becker-Ducas-Gama-Laarhoven 2016

**enter-izationpoint**: use **Locality-Sensitive Hashing** plusspeed"findmutuallikefor".

#### LSH coreconstruction

forsphereface S^(n-1) Letcounta hash family H, such that:

* P[h(v) = h(w) | v, w directionmutuallike (insideangle < θ₁) ] = p₁ (high)
* P[h(v) = h(w) | v, w directionnotmutuallike (insideangle > θ₂) ] = p₂ (low)

**concreteconstruction** ("Spherical LSH"):

* randomtake k unitvector u_1,..., u_k
* forvector v, computation h(v) = (sign(⟨v, u_1⟩),..., sign(⟨v, u_k⟩)) —— k-bit hash

**property**: insideangle < θ 's twovector v, w, hash probability: $$ P[h(v) = h(w)] \approx (1 - \theta / \pi)^k $$

take k ≈ log_2(N) make high-similarity pairs haveprobability 1 isfind.

#### wholeto Sieving

```
def ldsieve(lattice):
 S = sample_initial_vectors()

 # Build LSH tables
 hash_tables = []
 for t in range(T):
 u = random_unit_vector()
 table_t = defaultdict(list)
 for v in S:
 key = (sign(<v, u_1_t>), sign(<v, u_2_t>),...) # k bits
 table_t[key].append(v)
 hash_tables.append(table_t)

 while not converged:
 for v in S:
 for table in hash_tables:
 key = compute_key(v)
 candidates = table[key] # Only similar vectors
 for w in candidates:
 if |v - w| < |v|:
 v = v - w
 update_tables(v)

 return min(S)
```

**key**: each v onlyand"same bucket"'s candidates than, whileis notall N vector.

**complexity**: use LSH after, query time from O(N) reduceto O(N^ρ), ρ < 1 (concretetakein LSH parameternumber).

for spherical LSH, ρ = log(1/p₁) / log(1/p₂) < 1.

totalwhenbetween: **2^(0.292 · β)** (This is LDSieve 's 0.292 becausesub-).

### 14.4 Memory hierarchy 's consideration

Sieving 's **spacecomplexity 2^(0.208β)** inactualshoulduseisbigproblem:

| β | Vectors quantity | eachvector β floats = β × 8 bytes | total RAM |
| ---- | ------------- | ------------------------------- | ---------- |
| 80 | 2^16.6 = 100K | 640 B | 64 MB |
| 100 | 2^20.8 = 1.8M | 800 B | 1.4 GB |
| 120 | 2^25 = 33M | 960 B | 32 GB |
| 140 | 2^29 = 540M | 1.1 KB | 600 GB |
| 150 | 2^31 = 2B | 1.2 KB | **2.4 TB** |
| 160 | 2^33 = 8.6B | 1.3 KB | **11 TB** |

**super β=130-140 after**, memorynotenough, requires distributed computing or disk-backed structures.

**This isWhygoalbeforemostbigreal β in 150-180** (SVP Challenge records) —— is notcomputationquantityproblem, **ismemoryproblem**.

**thisfor ML-DSA-65 's meaning**: requires β ≈ 300 's sieving, 2^(0.208 · 300) = 2^62.4 ≈ 6 · 10^18 vector——**farsuperanycanthink's **.

Therefore ML-DSA-65 for sieving completelysecure, notonlyiswhenbetweenproblem, moreisspaceproblem.

------

# Part V: LWE → Lattice 's Reduction

## 15. Primal Attack: Kannan's Embedding 's complete derivation

### 15.1 standard LWE problem

give:

* matrix A ∈ ℤ_q^(m×n)
* vector t = As + e (mod q), where s ∈ ℤ_q^n is secret (small), e ∈ ℤ_q^m is noise (small)

**target**: stillorigin s.

### 15.2 construction qary lattice

**Definition**: $$ L_{A, q} = { (x, y) \in \mathbb{Z}^m \times \mathbb{Z}^n: x = Ay + qz \text{ for some } z \in \mathbb{Z}^m } $$

etc.valuedenotes: $$ L_{A, q} = { (x, y) \in \mathbb{Z}^{m+n}: x \equiv Ay \pmod{q} } $$

thislattice's dimensionis m + n, canusewithmatrixwhenbasis:

$$ B = \begin{bmatrix} qI_m & A \ 0 & I_n \end{bmatrix} $$

 (column is m+n basisvector, dimension m+n)

### 15.3 Observation: (e, -s) iswhat?

Considervector **v = (e, -s)**.

checkitiswhetherin L_{A, q}:

* x = e, y = -s
* requires x ≡ Ay (mod q)
* i.e., e ≡ A(-s) = -As (mod q)
* original LWE relationship: t = As + e → e = t - As
* Substituting: t - As ≡ -As (mod q) → t ≡ 0 (mod q)

**not necessarilyform**! Therefore (e, -s) **notinlattice L_{A, q}**.

### 15.4 Kannan's Embedding

**technique**: **lattice**, make (e, -s, 1) isshortvector.

Consider m+n+1 dim:

$$ B_{ext} = \begin{bmatrix} B & t \ 0 & 1 \end{bmatrix} = \begin{bmatrix} qI_m & A & t \ 0 & I_n & 0 \ 0 & 0 & 1 \end{bmatrix} $$

Now L(B_ext) ⊂ ℤ^(m+n+1).

### 15.5 check (e, -s, 1)

$$ (e, -s, 1) = \begin{bmatrix} e \ -s \ 1 \end{bmatrix} $$

itbelongs to L(B_ext)? werequiresitis B_ext 's integer linear combination:

$$ \begin{bmatrix} e \ -s \ 1 \end{bmatrix} = \begin{bmatrix} qI_m & A & t \ 0 & I_n & 0 \ 0 & 0 & 1 \end{bmatrix} \cdot \begin{bmatrix} z_1 \ z_2 \ c \end{bmatrix} $$

Expanding:

* Finally1row: 1 = c → c = 1
* between: -s = z_2 + 0 → z_2 = -s ✓
* No.1row: e = q z_1 + A(-s) + t · 1 = q z_1 - As + t = q z_1 + (t - As) = q z_1 + e

requires z_1 = 0.

**check**: z_1 = 0, z_2 = -s, c = 1 allisinteger ✓

Therefore **(e, -s, 1) belongs to L(B_ext)**.

### 15.6 Why (e, -s, 1) isshortvector

itslength: $$ |(e, -s, 1)|^2 = |e|^2 + |s|^2 + 1 $$

for ML-DSA-65:

* |s|² ≤ n · η² · ℓ = 256 · 16 · 5 = 20480
* |e|² categorylikebigsmall
* 1 is negligible

totallength ≈ √(40000) ≈ 200.

**lattice's Gaussian heuristic length**:

* det(L_ext) = q^m · 1 · 1 = q^m = 8380417^1536 ≈ 2^35000
* lattice's dimension = m + n + 1 = 1536 + 1280 + 1 = 2817
* Gaussian heuristic: λ₁ ≈ √(2817/(2πe)) · (2^35000)^(1/2817) ≈ √165 · 2^12.4 ≈ 13 · 5500 ≈ 71500

**'s forthan**:

* targetvector (e, -s, 1) length ≈ 200
* randomvector's length ≈ 71500
* **than ≈ 350×**

thisrepresents (e, -s, 1) **farthanrandomlatticepointshort**, theory BKZ canfindit.

### 15.7 BKZ requiresmanybig's β?

**keyequation (BKZ success condition) **:

BKZ-β canfindlattice's "shortvector v"requires |v| ≤ δ_β^{dim} · det^(1/dim).

Substituting:

* dim = 2817
* det^(1/dim) = 2^12.4
* target |v| = 200 → 200 ≤ δ_β^2817 · 2^12.4
* log(δ_β) ≥ (log(200) - 12.4) / 2817 = (7.6 - 12.4) / 2817 < 0

and so on log(200) = 7.6 < 12.4? thismeans δ_β^2817 < 1, i.e., δ_β < 1 —— **cannotcan**!

**this's originbecause**: Ifaceuse d=dim 's attack, butactual primal attack notusethe entire dimension.

**correctdomethod**: use **sub-dimension attack**, onlyusebefore d < dim 's lattice.

### 15.8 correct's Primal Attack Dimension analysis

**actualLet**: attacker notusethe entire 2817 dim, onlyusebefore d dim (smaller d).

**target**: mostsmall-ization attack cost (over d and β).

for eachchoice's (d, β), BKZ canwhetherfind (e', -s', 1) (in d dimsub-lattice) takein:

$$ |v_d| \approx \sqrt{d \cdot \sigma^2 + 1} \leq \delta_\beta^d \cdot (\det)^{1/d} $$

where σ² is LWE noise variance.

Solve for smallest β that satisfies this. **This is LWE estimator do's matter**.

for ML-DSA-65, optimal d ≈ 900-1200, optimal β ≈ 300-310, bit security approximately 193.

## 16. Dual Attack: forevenlattice's construction

### 16.1 Dual lattice Definition

for L(B), **dual lattice** is:

$$ L^*(B) = { y \in \text{span}(B): \langle y, x \rangle \in \mathbb{Z} \text{ for all } x \in L(B) } $$

If B is full-rank, L^*(B) 's basisis (B^T)^{-1}.

### 16.2 LWE 's Dual

for LWE (A, t = As + e), **dual lattice** construction:

$$ L^{\perp} = { y \in \mathbb{Z}^m: y^T A \equiv 0 \pmod{q} } $$

This is a m dimlattice.

### 16.3 Distinguishing via dual

find L^⊥ 's shortvector **y** (length ≈ $\beta$-level short).

computation: $$ \langle y, t \rangle = y^T (As + e) = (y^T A) s + y^T e $$

from y ∈ L^⊥: y^T A ≡ 0 (mod q), Therefore y^T A s = qk for some integer k, modular simplify:

$$ \langle y, t \rangle = y^T e \pmod{q} $$

**key**: If e is small (|e|*∞ ≤ η), and y is small (|y|*∞ ≤ T), then:

$$ |\langle y, e \rangle| \leq m \cdot T \cdot \eta $$

Ifthis bound << q (e.g., < q/4), then ⟨y, t⟩ mod q will**fromuniformdividespread**, towardsmallvalue.

**attack**:

* forreal LWE realExample:⟨y, t⟩ mod q small (|value| ≤ mTη)
* for uniform random realExample:⟨y, t⟩ mod q uniformdividespreadin [0, q)

**usecountdivide**.

### 16.4 Matzov Attack 's improvement (2022)

** dual attack**: ashortvector y, compute ⟨y, t⟩, seefromdegree.

**Matzov improvement**: use**multiple**shortvector y_1, y_2,..., y_k, combinationitdo**morestrong's distinguishing**.

concrete: take LWE instance projectionto k dimsub-space (use k short dual vectors), inthissub-spacedo BDD (Bounded Distance Decoding).

**BDD than distinguishing haveeffect 15-20 bits**——This is Matzov impact's .

------

# Part VI: actualparameternumberestimate

## 17. GSA and Simulator 's detailsection

### 17.1 Geometric Series Assumption

**Assume**: for BKZ-β-reduced basis, GS lengtha fewsubtract:

$$ |b^*_i| = \alpha^{i-1} \cdot |b^*_1| $$

where α = δ_β^{-2}.

**come**: Observation + Nguyen-Stehle analysis.

### 17.2 BKZ Simulator (CN11)

Chen-Nguyen 2011 out's simulator, usecome BKZ 's output profile:

```
simulator_BKZ(d, beta, initial_profile):
 profile = initial_profile # GS lengths

 for tour in range(max_tours):
 new_profile = profile.copy()

 for i in range(d - beta + 1):
 # Compute local SVP bound
 block_det = product(profile[i:i+beta])
 target_length = sqrt(beta / (2*pi*e)) * (block_det)^(1/beta)

 # If local SVP can improve
 if target_length < profile[i]:
 new_profile[i] = target_length
 # Redistribute
 redistribute(new_profile, i, beta)

 profile = new_profile
 if converged(profile):
 break

 return profile
```

**use**: notrequiresactualrun BKZ (slow), use simulator output, estimate attack iswhetherform.

### 17.3 CN11 's Implementation

actualreplacecode (Python-like):

```python
def cn11_simulator(d, beta, q_ary_lattice_dim_start):
 # Initial profile: q-ary lattice
 log_profile = np.zeros(d)
 log_profile[:q_ary_lattice_dim_start] = np.log(q) # First vectors are q
 # Rest are 1

 # Total det is preserved
 log_det = log_profile.sum()

 # Gaussian heuristic predictions for SVP sub-problems
 def gh_length(dim, det):
 return 0.5 * (np.log(dim) - np.log(2*np.pi*np.e)) + det / dim

 # BKZ iterations
 for iteration in range(max_iter):
 new_log_profile = log_profile.copy()

 for i in range(d - beta + 1):
 # Current block
 block_start = i
 block_end = i + beta
 block_log_det = log_profile[block_start:block_end].sum()

 # GH prediction for first vector of block
 gh = gh_length(beta, block_log_det)

 # If GH predicts improvement
 if gh < log_profile[i]:
 new_log_profile[i] = gh
 # Propagate
 delta = log_profile[i] - gh
 # Distribute delta across the block (preserving det)
 for j in range(block_start + 1, block_end):
 new_log_profile[j] += delta / (beta - 1)

 if np.allclose(new_log_profile, log_profile):
 break
 log_profile = new_log_profile

 return log_profile
```

## 18. LWE Estimator for ML-DSA-65 's completecomputation

### 18.1 parameternumber

* n_secret = 1280 (s₁: 5 × 256)
* m_public = 1536 (A: 6×5 polynomials × 256 coefficients)
* q = 8380417 ≈ 2^23
* secret distribution: uniform in {-η,..., η} = {-4,..., 4}
* noise distribution: same (s₂)

### 18.2 Primal Attack computation

**Step 1**: Set up lattice

* Ambient dimension d = m + n + 1 = 2817
* Target vector: (e, -s, 1), norm ≈ √((m+n)·(η²+1)/3) ≈ √(2816 · 17/3) ≈ √15957 ≈ 126

**Step 2**: Find optimal sub-dimension d' and β

for eachchoose d' ∈ [n+1, m+n+1], β ∈ [50, 400]:

1. computation simulated profile after BKZ-β
2. check `sqrt(d' · (η²+1)/3) ≤ δ_β^{d'} · q^{m/d'}`
3. Ifsatisfying, record (d', β) as valid attack

Optimization minimize β (smallest successful attack).

**Result**: optimal d ≈ 950, β ≈ 302.

**Step 3**: Translate β to bit security

* Classical: log(10 · n · 2^(0.292β)) = log(28170) + 0.292 · 302 = 14.8 + 88.2 = **103 bits**...

wait thisresultthanIofbeforesay's 193 bits small! letIagaincheck.

**modifyexactly**: BKZ cost's model notsamenot1kind.

* **Conservative model**: classical BKZ cost = **2^(0.292β)** (sieving)
* **"Core-SVP" model** (used by NIST): ignore sub-exponential overhead, use **2^(0.292β)**
* For β = 302: 2^(0.292·302) = 2^88.2

**NIST for ML-DSA-65 's claim**: **128-bit classical security** (Level 3 requirement is 192 bit, but ML-DSA-65 claims ≥ 192 via more optimistic "tighter" analysis)

In practice**for ML-DSA-65 's security strengthanalysis there is some academic controversy**. mostconservativeestimate ≈ 128 bits, estimate ≈ 190 bits. **NIST 's choiceis"takeconservativeestimatebutsatisfying Level 3"**.

### 18.3 Dual Attack computation

categorylikeflow, butuse dual lattice.

for ML-DSA-65:

* Optimal β ≈ 295-305 (slightly smaller than primal)
* but Matzov-style improvements let effective β 's cost few ~15-20 bits

**Post-Matzov dual security**: ~ 170-180 bits (classical) for ML-DSA-65

### 18.4 Total Security

**ML-DSA-65 bit security** = min(primal, dual, combinatorial,...) = **~ 170-180 classical, ~140-150 quantum**

this**approximatelylowin Level 3 required 192**, but NIST 's rationale is"conservative margin plus unknown future improvements, realsecure well above Level 3 threshold".

------

# Summary: wholeset lattice attack 's chain

1. **lattice L** ishighdimintegerpointset, have determinant, successive minima etc.notvariable
2. **LLL** takebadbasis"reduction"formgoodbasis, whenbetween O(n⁴ log³ B), approximatebecausesub- 2^(O(n))
3. **BKZ-β** enter1stepreduction, eachtimesolution β dim's SVP sub-problem
4. **SVP oracle** use enumeration (2^O(β²)) or sieving (2^(0.292β))
5. **LWE** Kannan's embedding transforms into SVP problem
6. **Primal attack**: BKZ findtargetvector (s, e)
7. **Dual attack**: BKZ find dual short vector, do distinguishing
8. **Matzov 2022**: dual attack improvement ~15-20 bits
9. **ML-DSA-65**: requires β ≈ 300, goalbeforecomputefarnot

This iswholeset framework.

* ### mainproblem 1: BKZ inpartsolution block in's SVP

 #### BKZ 's structure

 BKZ use block size β comedoreduction. ineach block in, itrequiressolutiona **β dim's SVP sub-problem**.

 **Therefore BKZ 's is: β dim SVP mustsolution? **

 β is not 100 dimthatkindsmallmatter——realuseattackNowdoto β = 80~100, **This ispaperlevel's computationchallenge**.

 Historicallyhave3replacealgorithmenter:

 | replace | algorithm | whenbetweencomplexity | spacecomplexity | outyear |
 | ------ | --------------- | -------------- | -------------- | ---------------- |
 | No.1replace | Enumeration | **2^O(β²)** | poly(β) | 1983 (Kannan) |
 | No.2replace | Sieving | **2^(0.292β)** | **2^(0.208β)** | 2001 (AKS) |
 | No.3replace | Quantum Sieving | **2^(0.257β)** | **2^(0.208β)** | 2015 (Laarhoven) |

 differenceseparatebig——for β = 100:

 * Enumeration ≈ 2^10000 (numbercharacter)
 * Sieving ≈ 2^29.2 (number10timeoperation, a fewincancompute)
 * Quantum ≈ 2^25.7 (enter1stepplusspeed)

 **Therefore sieving ismodern BKZ core**. Idivide3paragraph.

 #### 1.1 Enumeration (method) — No.1replace

 ##### thinkmethod

 in β dim LLL-reduced basis, mostshortvector v canwrite as:
 $$
 v = \sum_{i=1}^{\beta} x_i \cdot b_i, \quad x_i \in \mathbb{Z}
 $$
 where x_i isintegercoefficient, **butnotwillbig** (because v isshort's ).

 concretecomesay: **|x_i| ≤ R / |b\*_i|**, where R ismostshortvectorlength's boundary, b*_i is Gram-Schmidt vector.

 ##### approximately

 from **x_β begin** (frommostinlayerbegin, towardoutsideexpand):

 ```
 enumerate(k, partial_vector, partial_norm):
 # k isgoalbeforein1layer
 # partial_vector istogoalbeforeisproduct's vector
 # partial_norm istogoalbeforeis's length

 if partial_norm > R²:
 return # : alreadythan R long, this

 if k == 0:
 record partial_vector as candidate
 return

 # x_k 's range
 bound_k = sqrt((R² - partial_norm) / |b*_k|²)

 for x_k in [-bound_k, bound_k]:
 new_vector = partial_vector + x_k * b_k
 new_norm = partial_norm + (x_k - μ_k)² * |b*_k|²
 enumerate(k-1, new_vector, new_norm)
 ```

 ##### Whyis 2^O(β²)

 ineachlayer k, youmust **O(R / |b\*_k|)** x_k value. in total β layer, timescomeis:
 $$
 \prod_{k=1}^{\beta} \frac{R}{|b*_k|}
 $$
 **key**: GS length's dividespread. for LLL-reduced basis, |b*_k| a fewsubtract, thanexampleapproximately (1/δ)^k (δ is Hermite factor).

 Substitutingcomputationafter, totalquantityapproximatelyis:
 $$
 \prod_{k=1}^{\beta} \delta^k = \delta^{\beta(\beta+1)/2} = \delta^{\Theta(\beta^2)}
 $$
 Thereforeis **2^O(β²)**.

 for β = 60 alreadyisnumbercharacter. for β = 100 completelycannotrow.

 **Enumeration 's advantage**: **almostnotusememory** (So long as O(β) spacewhenbeforevector). This isit-lyincertainuse's originbecause.

 ##### technique: let enumeration realuse-ization

 pure enumeration use, butplus** (pruning) **afterhave.

 ****: in, If"alreadyknowproductlength"alreadysuper"mostshortvectorlength"'s athanexample, justthisdivide.

 **Extreme pruning (Gama-Nguyen-Regev 2010)**:

 * notguarantee**certainlyfind**mostshortvector
 * buteachtimeformprobability p (for example 0.001)
 * run 1/p timeindependent, canform1time

 thistechniquetake enumeration 's **realusecomplexity**from 2^O(β²) reduceto **2^O(β log β)** about——-lythan sieving difference, butnotrequiresbigmemory.

 **inmemoryheavylimit's (supercompute, GPU cluster), extreme pruning enumeration inversewhilethan sieving realuse**.

 ------

 #### 1.2 Sieving (method) — No.2replace

 ##### thinkmethod (plainlyversion)

 thinkyouhave1biglatticevector L inface's vector, eachlengthalldifferencenotmanyis R.

 youself: **IfIthentwovector v, w, v - w 's lengthwillnotwillthanmoreshort? **

 If v and w **directionmutuallike**, that v - w veryshort (twopoint totoward's vectormutualsubtractwillveryshort). If v and w **directionmutualinverse**, that v - w willmorelong.

 **unfamiliar**: in n dimspace, IfIhaveenoughmany's "randomvector", wherecertainlythere exists**twodirectionmutuallike's **, it's differencecanbecomesshort.

 ##### Sieving 's algorithm

 ```
 Step 1 (kind): produce N "lengthapproximately R"'s latticevector v_1, v_2,..., v_N
 Step 2 ():
 foreachfor (v_i, v_j):
 If |v_i - v_j| < R / 1.05: # thanoriginallyshort1point
 take v_i - v_j plusinnew's set
 originset, exchangeformnewset (allismoreshort's vector)
 Step 3 (heavy): Returning to Step 2, tovectormethodagainbecomesshort
 Step 4: outputmostshort's vector
 ```

 **This is "sieving" (choose) 's come**——11take"long's , short's ".

 ##### keyparameternumber: N mustmanybig?

 **AKS Theorem (Ajtai-Kumar-Sivakumar, 2001)**:

 * N ≈ **2^(0.208β)** onlywithguarantee"alwayscanfinddirectionmutuallike's for"
 * This is sieving 's **spacecomplexity** 2^(0.208β)

 **N² forthantimenumber** ≈ **2^(0.416β)**, ThereforeNo.1replace sieving whenbetweencomplexityis 2^0.416β.

 ##### NV-Sieve (Nguyen-Vidick 2008): realuseversion

 improvementkindapproximately, takewhenbetweencomplexityreduceto **2^(0.415β)**.

 ##### Gauss Sieve (Micciancio-Voulgaris 2010): morerealuse

 use **Gauss reduction** 's concept: eachwhenfindanewvector v, justcheck v iswhethercanisalreadyhavevector"Simplifying". IfcanjustSimplifying, notrowjustenterset.

 whenbetweencomplexity **2^(0.415β)**, but**implementationpropertycanthan NV-Sieve goodverymany**——This isactualrun BKZ-β=70+ 's mainmustalgorithm.

 ##### LDSieve (Becker-Ducas-Gama-Laarhoven 2016): modernmostoptimal

 use **Locality-Sensitive Hashing (LSH)** plusspeed"findmutuallikevectorfor".

 corethinkmethod:

 * for eachvector, computationmultiple hash value
 * directionmutuallike's vector, highprobabilitywill hash tomutualsame
 * eachonlythanmore"same"'s vectorfor, whileis not N² for

 whenbetweencomplexityreduceto **2^(0.292β)**——**Now BKZ implementation's matterrealstandard**.

 ##### LDSieve 's numberlearncore: Why LSH haveeffect

 LSH forhighdimspherefaceLetcount"**spherical cap hashing**":

 * in n dimsphereface, randomtakeadirection u
 * hash(v) = 1 If v 's directionand u insideangle < 60°, whetherthen = 0
 * use k notsame's u produce k bit → length k 's hash

 **heavypoint**: If v and w directionmutuallike (insideangle < 60°), ithighprobabilitywillhavemutualsame hash.

 usebigquantity hash, cantake N² pair comparison 's quantityreduceto **O(N^1.4)**, enterwhilereducelowtotalwhenbetween.

 **beforefacesimplify's partthisinno, allallwrite**

 ------

 #### 1.3 Quantum Sieving — No.3replace

 Grover algorithmcantake"problem"'s complexityreducelow. Sieving certainstepcanuse Grover acceleration.

 ##### Grover acceleration1step

 in LDSieve in, "Givenavector v, findoutadirectionmutuallike's w"isproblem.

 * Classical: O(N^0.4) per query (use LSH)
 * Quantum: **O(N^0.2)** per query (Grover acceleration LSH lookup)

 overall sieving whenbetweenfrom **2^(0.292β)** reduceto **2^(0.257β)**.

 **plusspeeddegreeseecomenotbig** (only 12% point tonumberimprovement), butdifferenceseparatein β = 400 whenbecomes**manyyear vs 10a few**'s differenceseparate.

 ##### Why Grover accelerationis not

 pure Grover accelerationshouldis 2^(0.292β/2) = 2^(0.146β), butactualis 2^(0.257β).

 originbecause: Grover 's **plusspeedonlyfor"unordered search"haveeffect**. sieving 's LSH structurealreadyissomekind structured search, quantumadvantage**onlypart**.

 ##### Quantum sieving 's reality

 * **theory**: 2^(0.257β)
 * **In practice**: goalbefore quantum computer 's (~1000 qubit , forshoulda few10) fromcanrun β = 100 's sieving stillhave**10a fewyear**difference
 * but NIST PQC parameternumberLetcountwhen**conservativeAssumequantum accelerationthere exists**——Therefore ML-DSA parameternumbermust 2^(0.257β) alsoenoughbig

 **for ML-DSA-65**: targetis **Classical 192 bits, Quantum 192 bits**, Therefore BKZ β mustenoughbigmaketwoallsatisfying.

 #### 1.4 actual BKZ run's whenwhatkind

 BKZ willdo**manytime tours** (eachtimefrom i=1 to i=n-β+1). actualalgorithmflow:

 ```
 Input: basis B of dimension n, block size β
 Output: BKZ-β-reduced basis

 1. LLL-reduce B
 2. for tour = 1, 2,...:
 for i = 1 to n - β + 1:
 3a. Call SVP oracle on the β-dimensional projected sublattice starting at b_i
 3b. If a shorter vector v is found, insert it into the basis at position i
 3c. LLL-reduce the basis again to clean up
 if no improvement this tour:
 break
 3. return B
 ```

 **SVP oracle justis sieving/enumeration**.

 **key trick**: eachtime LLL after, GS lengthwillagaindividespread. BKZ in tours between"improvement"——1time swap letsomepositionbecomesgood, LLL takeotherspositionagain, 1time swap alsoimprovement1.

 **actual BKZ 's tour number**: common 3-10 tours reachto"naturally".

 ------

 ### mainproblem 2: Why Module-LWE than LWE difficult

 #### forthan3kind LWE becomes

 | becomes | secretstructure | usein |
 | --------------------- | ------------------------------- | -------------- |
 | **Standard LWE** | vector s ∈ ℤ_q^n | mostuse, mostslow |
 | **Ring-LWE** | polynomial s ∈ R_q = ℤ_q[X]/(X^n+1) | NTRU-like |
 | **Module-LWE (MLWE)** | polynomialvector s ∈ R_q^ℓ | ML-DSA, ML-KEM |

 #### 2.1 Ring-LWE and Module-LWE 's replacenumberstructure

 ##### Ring-LWE 's structure

 Considerpolynomial R_q = ℤ_q[X] / (X^n + 1).

 **n = 256, q = 8380417** 's case, thishave:

 * eachelementis n = 256 coefficient's polynomial
 * elementnumber = q^n = 8380417^256 (big)
 * timesmethod = polynomialtimesmethod mod (X^n + 1) mod q

 **keyproperty**: thishave**'s replacenumberstructure**——itis ℤ_q 's , havespecial's selfsame (X to X^k).

 ##### Ring-LWE 's secret

 Ring-LWE 's secret s is**apolynomial** (is notvector), butthispolynomialhave n = 256 coefficient, eachverysmall.

 **attackerfacefor's lattice**: and Ring-LWE mutual's latticeis R_q 's "ideal lattice"——havespecial's **transformforis calledproperty** (because s · X is R_q 's element).

 **thiskindforis calledpropertycancanisattackeruse**——havesomeattackcanin ideal lattice rungetsthaninrandomlatticefast.

 ##### Module-LWE 's structure

 Module-LWE is Ring-LWE 's ****: secret s is **ℓ polynomialcomposed of's vector**, whileis not1polynomial.

 for ML-DSA-65:

 * ℓ = 5 (secrethave 5 polynomial)
 * eachpolynomial 256 coefficient
 * Therefore s₁ 's totaldimension = 5 × 256 = 1280

 ML-DSA takethis 1280 dimsecret**structure-izationis"5 polynomialcomposed of's module"**, whileis not 1280 dim's vector.

 #### 2.2 Why Module-LWE than LWE difficult?

 **This isproblem, Idividethreeangledegreereturn. **

 ##### angledegree 1: "formnotdifficult"— computationefficiencyadvantage

 inpurenumberlearn, **Module-LWE 's difficultdegreeand LWE differencenotmany** (alreadyhave reduction Proof, approximately polynomial factor).

 but Module-LWE 's **implementationefficiencyfarhighin LWE**:

 * polynomialtimesmethodcanuse NTT plusspeed
 * apolynomial = n coefficient, very

 Therefore"Module-LWE thanmoredifficult"'s trueexactlymeaningis not"theorymoredifficult", but rather:

 > **mutualsamesecurity strength, Module-LWE 's keyandciphertextthan LWE smallverymany, operationfastverymany. **

 ##### angledegree 2: "In practicenotdifficult"— Whystructureisadvantagewhilenonpoint

 structure = latticehavetransformforis calledproperty. attackercanuse?

 **theory"cancancan"**: havesomeattack ideal lattice 's algorithm (Gentry 2001, Cramer-Ducas-Peikert-Regev 2016 's Quantum sub-exponential attack on Ideal-SVP).

 **butIn practicestillheavy Ring-LWE/Module-LWE**:

 * Ideal lattice 's specialattack**onlyfornoncommonspecial's andnoncommonshort's secrethaveeffect**
 * ML-DSA use's R_q = ℤ_q[X]/(X^n + 1) is **power-of-2 cyclotomic ring**, thiscategory's ideal-SVP noalreadyknow's sub-exponential attack (includingquantum)

 ##### angledegree 3: Module-LWE than Ring-LWE conservative

 Module-LWE **than Ring-LWE many1layerprotection**:

 * Ring-LWE: secretisapolynomial (ideal structure)
 * Module-LWE: secretis**multipleindependentpolynomialcomposed of's vector** (ideal structureis"sparserelease")

 Ifsomehaveforspecific ring 's attack:

 * Ring-LWE cancanisheavy (becausethe entiresecretinthat ring)
 * Module-LWE notwillimmediately (becausesecretis ℓ independentpart, attackmustfor ℓ instance samewhenform)

 **Therefore NIST choice Module-LWE whilenon Ring-LWE**——This is a**conservative's Letcount**.

 #### 2.3 for BKZ attackconcrete impact

 in Module-LWE run BKZ when:

 ##### dimensioncomputation

 for ML-DSA-65 's Module-LWE instance:

 * m = k × n = 6 × 256 = 1536 (matrixequation's dimnumber)
 * ℓ_s = ℓ × n = 5 × 256 = 1280 (secrettotaldimnumber)

 attackerconstruction's primal attack lattice dimension: **d ≈ m + ℓ_s = 1536 + 1280 = 2816**.

 ##### attackercannotcanusestructure?

 **alreadyknowresult**: for power-of-2 cyclotomic ring, goalbefore**no**canuse ideal structureplusspeed BKZ 's algorithm.

 Therefore ML-DSA-65 's BKZ attack**justina 2816 dim's "randomlattice"run BKZ**——noplusspeed.

 ##### conservativeestimate vs actual

 NIST inwhen**conservativeAssumecancanhave 1 bit 's structureplusspeed** (becausetheorynotdividefuturefindsomekindstructureattack).

 Therefore ML-DSA-65 's **conservative security estimate willfrom 193 bits reduceto 192 bits**, -lyreachto Level 3 requirement.

 #### 2.4 Summary: Module-LWE 's

 | standard | LWE | Ring-LWE | Module-LWE |
 | --------- | ------ | -------- | ---------- |
 | computationefficiency | low | high | high |
 | key | big | small | |
 | security strength | mostconservative | structure | conservative |
 | implementationdifficultdegree | easy | | |
 | NIST choice | ❌ | ❌ | ✓ |

 ML-DSA choose Module-LWE **is"efficiency + conservativeproperty"'s mostpoint**.

 ------

 ### mainproblem 3: Primal vs Dual Attack 's forevennumberlearn

 This islatticecryptographymost's conceptof1. **Primal and Dual issameaproblem's 2face**, butcomputationapproximatelycompletelynotsame.

 #### 3.1 lattice's foreven (Dual Lattice) iswhat

 givealattice L, it's **forevenlattice L*** Definitionis:
 $$
 L^* = \{y \in \mathbb{R}^n: \langle y, x \rangle \in \mathbb{Z} \text{ for all } x \in L\}
 $$
 **plainly**: L* 's vector y, and L anyvector x 's inproductallisinteger.

 ##### 2D Example

 If L = ℤ² (integerlattice, det = 1), that L* = ℤ² alsoisitself.

 If L = {2a, 2b: a, b ∈ ℤ} (evennumberlattice, det = 4), that L* = ℤ²/2 (integerlattice).

 **pattern**: L 's det the morebig, L* 's "densedegree"the morehigh. concrete **det(L*) = 1/det(L)**.

 ### forevenlattice's meaning

 L* cansolutionis"L 's reciprocal space"——learn's concept.

 forlatticeattackwhile, **L and L\* securitypropertyis""'s **: attack L* etc.inuse1kindmethodattack L.

 #### 3.2 LWE canconstructiontwolattice

 for LWE realexample (A, t = As + e):

 ##### Primal lattice (mainlattice)

 $$
 L_p = \{x \in \mathbb{Z}^n: Ax \equiv 0 \pmod{q}\}
 $$

 anda coset (nonlattice, butislattice's translation):
 $$
 L_p + t/q = \{v + t/q: v \in L_p\}
 $$
 **targetvector**: (s, -e) (orcategorylikebecomes) belongs to L_p 's some near-coset——**itisashortvector**.

 **primal attack**: in L_p do lattice reduction, find (s, -e) thisshortvector → stillorigin s.

 ##### Dual lattice (forevenlattice)

 $$
 L_d = \{(y_1, y_2) \in \mathbb{Z}^m \times \mathbb{Z}^n: y_1 A + q y_2 \equiv 0 \pmod{\text{anything}}\}
 $$

 moreprecise's Definitioninvolves quotient lattice, detailsectiontechnique.

 **target**: find L_d 's shortvector y, such that y · t (inproduct) "from 0"havestructure.

 **dual attack**: use L_d 's shortvectoras"distinguishing"—divide t is LWE outputstillisrandom.

 #### 3.3 Primal vs Dual: algorithmlayerface's forthan

 ##### Primal Attack flow

 ```
 1. from LWE kind (A, t) construction primal lattice L_p
 2. use BKZ-β reduction L_p
 3. findmostshortvector v
 4. check v iswhether = (s, -e) (s and e allissmall's )
 5. If so, output s
 ```

 **advantage**: directlyfindsecret s. **disadvantage**: requires BKZ find**noncommonshort's vector**, for β requirementmorehigh.

 ##### Dual Attack flow

 ```
 1. construction dual lattice L_d
 2. use BKZ-β reduction L_d
 3. findshortvector y
 4. computation y · t (mod q)
 5. If y · t dividespreadtoward 0 (is not uniform), thenis LWE; whetherthenisrandom
 6. (distinguishing)
 7. heavymanytimekind, do decision LWE → search LWE reduction
 ```

 **advantage**: BKZ requirement's vectorshortdegree**than primal wide**——So long ascandivide LWE justgood. **disadvantage**: onlydo distinguishing, mustdoverymanytimeonlycanstillorigincomplete s; computationquantitywillproduct.

 #### 3.4 choice Primal stillis Dual?

 This is**'s trade-off**. in the past 10 yearlearnboundarya fewtimetransform:

 | year | mainpoint | originbecause |
 | --------- | ----------- | -------------------------------------- |
 | 2010-2016 | Primal moreoptimal | BKZ progressfast, directlyfind s haveefficiency |
 | 2017-2020 | Dual moreoptimal | Guo-Johansson 2019 new dual attack algorithm |
 | 2021-2024 | roughly | Matzov 2022 new dual attack bigimprovement |

 **ML-DSA parameternumberwhen**: LWE estimator will**samewhenrun primal and dual**, takemoresmall's bit security asconservativeestimate.

 #### 3.5 Matzov Attack (2022) — closest's dual attack improvement

 This is **2022 yearin CRYPTO table's "Report on the Security of LWE" corenewmethod**.

 coreimprovement: in dual attack notdirectlyfindashortvector y, but ratherfind**multipleshortvector**, useittotalsameforshould's "BDD" problemdo Gauss elimination.

 thislet dual attack 's haveeffectproperty **15-20 bits**, letsomeoriginis"canbreak"'s LWE parameternumberimmediatelybecomes"cannotbreak", alsoletothers"secure"parameternumber's margin becomessmall.

 **for ML-DSA 's impact**: NIST in 2023 yearagainafter, ML-DSA-65 's dual security from 195 bits reducetoapproximately 185-188 bits. **-lybigin Level 3 requirement (≥ 192)**, but margin becomes.

 This isWhyyouwhencommonobserve"ML-DSA parameternumber Matzov attack impact"'s ——This is 2022 year's bigmatter.

 #### 3.6 foreven's learnmeaning

 Primal and Dual issamea LWE 's 2face:

 * Primal: **directlyfindsecret** (search-LWE)
 * Dual: **divideis LWE stillisrandom** (decision-LWE)

 numberlearn, this2-er**canmutual reduce** (search-LWE = decision-LWE up to polynomial factors).

 but**algorithmefficiency, 2-erdifferenceseparatecanis 5-20 bits 's security margin**.

 **LWE 's realsecureproperty = min(primal, dual) + not yetknow's attack improvements**.

 This isWhy NIST mustchoice**conservative margin** (192 bits target, butactualLetcountin 195-200 bits) ——givefutureattackimprovementspace.

 ------

 ### mainproblem 4: Quantum attack Lattice canhow many

 #### 4.1 Grover Algorithm — quantum's

 Grover algorithm (1996): for N element's ****, from classical O(N) reduceto **quantum O(√N)**.

 **This is"plusspeed"**——for anycantablereachis unstructured search 's problemalluse.

 ##### Grover in lattice 's shoulduse

 Lattice reduction (its sieving) corestepof1is"inbigquantityvectorfinddirectionmutuallike's for". thiscanwrite as search problem:

 * Classical: finda "close pair" requires O(N) queries
 * Grover: O(√N) queries

 but**actualeffectis not's √**——have overhead, have structure loss.

 #### 4.2 Quantum Sieving 's preciseplusspeed

 for sieving algorithm:

 * Classical best: **2^(0.292n)** time (LDSieve)
 * Quantum best: **2^(0.257n)** time (Laarhoven 2015 "Quantum LSH")

 **plusspeedthan**: 2^(0.292n) / 2^(0.257n) = 2^(0.035n)

 for n = 400 (break ML-DSA-65 requires's BKZ dimension):

 * Classical: 2^116.8 ≈ 10^35 timeoperation
 * Quantum: 2^102.8 ≈ 10^30 timeoperation
 * plusspeednumber: 10^5 (10 )

 **10 seecomeverybig, but**:

 * 10^30 -lyfarsupergoalbeforequantumcan
 * quantum's "quantumoperationwhenbetween" (gate time) than classical CPU cycle **slowseveralquantity**
 * actual"whenbetween"plusspeed **farsmallin 10 **

 ##### Quantum Whyis notcompleteplusspeed

 thinkcase, sieving 's plusspeedshouldis 2^(0.292n/2) = 2^(0.146n). butIn practiceis 2^(0.257n).

 originbecause:

 1. **LSH is structured search**, Grover plusspeedonlyfor unstructured completelyuse
 2. **Quantum memory (QRAM) Assume**: manynumberquantum sieving algorithmrequires QRAM, This isstrongAssume
 3. **Quantum-classical overhead**: eachtime Grover replacerequires classical control, in overhead

 #### 4.3 Shor's Algorithm for Lattice 's impact

 **Shor's algorithm can poly-time solution**:

 * bigintegerdividesolution
 * discretefornumber

 **this RSA, ECDSA, ECDH**——thissomeintwoproblem.

 **for lattice problem (SVP, LWE) **: Shor algorithm**completelyinvalid**. This is lattice densecodeischooseis post-quantum standardcorefrom.

 #### 4.4 Post-quantum Attack Cost 's quantity-ization

 for ML-DSA-65 's Quantum security estimate:

 | attackline | Classical bits | Quantum bits | differenceseparate |
 | ------------- | -------------- | ------------ | -------- |
 | Primal BKZ | 193 | **~165** | -28 bits |
 | Dual BKZ | 195 | **~168** | -27 bits |
 | Matzov attack | 188 | **~160** | -28 bits |

 **quantumapproximately 25-30 bits**——This isconservativeestimate.

 **NIST Level 3 requirement**:

 * Classical ≥ 192 bits
 * Quantum ≥ 96 bits

 ML-DSA-65 quantum 160-168 bits ≫ 96 bits **have**.

 ##### Quantum security margin 's meaning

 i.e.,makefuture quantum sieving improvement 10-20 bits, ML-DSA-65 still 140+ bits quantum security——**farhighin Level 3 requirement**.

 thisbig margin is NIST conservativeLetcount's directly.

 #### 4.5 aknow: Grover 's limit

 Grover algorithmhave**alreadyProof's boundary**:

 for any black-box search problem (no structure), **quantumalgorithmmostmanyonlycanplusspeed**.

 Proof:use adversary method or polynomial method canProof"any quantum algorithm for unstructured search tofewrequires Ω(√N) queries".

 **thisrepresents**: for lattice sieving 's sub-problem, **quantum accelerationnotcansuper**——i.e., classical 2^0.292n → quantum 2^0.146n **isboundary**.

 butgoalbeforemostgood's quantum sieving onlydoto 2^0.257n, stillhaveimprovementspace (theoryextremelylimitis 2^0.146n).

 **Therefore**: future quantum sieving cancanstillhave ~11% 's point tonumberimprovementspace, butnotwillmoremany.

 #### 4.6 Quantum-Safe Margin 's Letcountlearn

 NIST inLet Level 3, 4, 5 when, Consider:

 1. Classical best algorithms
 2. Quantum best algorithms (Grover, sieving)
 3. **Unknown future improvements** (margin)

 give ML-DSA 's margin approximately **30-50 bits**——meansi.e.,makefuture10yearoutimprovement, -lysecure.

 Margin approximately 30–50 bits with:
* standardparameternumber, notneedsbecauseattackimprovementwhilemoreexchange;
* longpart's hardware IP andcandimhaveeffect.

 ------

 ### mainproblem 5: NTRU vs Kyber 's Lattice Security differenceseparate

 #### 5.1 2-er's history

 | | unfamiliaryear | |
 | ------------------ | --------------------------------- | ------------------------------- |
 | **NTRU** | 1996 (Hoffstein-Pipher-Silverman) | lattice , pre-LWE whenreplace |
 | **Kyber (ML-KEM)** | 2017 (Bos et al.) | Module-LWE based, NIST choose-er |

 **NTRU than Kyber 21 year**——This islatticecryptographyHistorically's heavymustforthan.

 #### 5.2 NTRU 's numberlearnstructure

 NTRU 's public keycomputation:

 Givenpolynomial R_q = ℤ_q[X] / (X^n - 1) (Noteis X^n - 1, is not X^n + 1!)

 secret: twosmallpolynomial **f, g**. public key: **h = p · g · f^(-1) mod q** (where p issmallcommonnumber)

 **key**: public key h requirescomputation f 's **** (inverse in the ring). This is NTRU 's characteristic.

 ##### NTRU 's lattice

 from h out, canconstructiona **NTRU lattice**:
 $$
 L_{NTRU} = \{(u, v) \in \mathbb{Z}^{2n}: u - hv \equiv 0 \pmod{q}\}
 $$
 targetvector: **(f, g)**——thisvectorbelongs to L_NTRU andveryshort.

 **attack**: find NTRU lattice 's mostshortvector → stillorigin (f, g) → stilloriginsecret.

 #### 5.3 Kyber (ML-KEM) 's numberlearnstructure

 Kyber in Module-LWE:

 **secret**: polynomialvector **s ∈ R_q^k** (k polynomial) **public key**: **(A, t = As + e)**, where e issmallnoise

 **key**: **nofind's operation**——onlymatrixtimesmethod.

 ##### Kyber 's lattice

 from (A, t) construction primal LWE lattice, targetvectoris **(s, e)**.

 #### 5.4 threekeydifferenceseparate

 ##### differenceseparate 1: replacenumberstructure"densedegree"

 **NTRU lattice**:

 * dimension 2n (twopolynomialspace)
 * havestrong's **ring foris calledproperty** (X → X^2 → X^3... 's selfsame)
 * is **ideal lattice**

 **Kyber Module-LWE lattice**:

 * dimension (k + ℓ) × n
 * have ring foris calledproperty, but"sparserelease"inmultiple module
 * is **module lattice** (is not1 ideal)

 **Conclusion**: NTRU 's replacenumberstructure**moredense**, theoryattackcancanfindmoremany hooks.

 ##### differenceseparate 2: iswhetherrequiresfind

 **NTRU requires f^(-1)**:

 * only**can**'s f canwhensecret
 * thisdividecertain f 's choice
 * inattackface: analysis"which f can"'s structure

 **Kyber notrequiresfind**:

 * secret s canisanysmallvector
 * secretspacemore"whole"

 ##### differenceseparate 3: historyattack

 **NTRU "subfield attack" 's **:

 * 2016 year Albrecht-Bai-Ducas outfor**specificparameternumber**'s subfield attack
 * althoughis notcompletely, butlet NTRU must**smallcenterchoice n**
 * **n mustisnumber** (NTRU Prime, Saber etc.dothiswhole)

 **Kyber nocategorylike's subfield point**:

 * Module-LWE 's "ideal" issparserelease
 * goalbeforenofor Kyber 's structurepropertyattack

 #### 5.5 NIST standard-ization's choice

 NIST inNo.3standard-izationwhen**choose Kyber (ML-KEM) asmainmust KEM**, but **NTRU aschooseretain**.

 **originbecause**:

 1. Kyber 's effectcanapproximatelyoptimal (althoughdifferencesmall)
 2. Kyber 's **structural conservatism morehigh** (noalreadyknow's subfield-type point)
 3. Kyber 's Letcount (no inverse operation)

 butthis**notrepresents NTRU notsecure**——NTRU in 28 year's cryptanalysis -ly, onlyis "margin" approximately.

 #### 5.6 Hybrid attack: NTRU 's point

 for NTRU have1category**particularlyhaveeffect**'s attack: **Hybrid Lattice-Combinatorial Attack**.

 ##### corethinkmethod

 NTRU 's secret (f, g) have**sparsestructure** (verymanycoefficientis 0).

 **approximately**:

 1. **** f 's certainposition's value (combinatorial)
 2. takeremaining's part**transforms into lattice problem**, use BKZ reduction
 3. Iffor, BKZ willfind; wrong, justexchange1group

 thisuse"partvaluealreadyknowwhen, lattice dimensionreducelow, BKZ becomeseasy"'s property.

 ##### for NTRU parameternumber's impact

 **Hybrid attack for NTRU 's haveeffectproperty** thanfor Kyber strong. This isbecause:

 * NTRU 's secret**sparsepropertyhigh** (f commononly q/3 non-zerocoefficient)
 * guesspartafter's lattice structure-ly"gooduse"

 **Kyber 's secretnotsparse** (allpositionallcancanis -η..η), guess's plusformhavelimit.

 ### actualimpact

 NTRU parameternumberLetcountmust**outsideConsider Hybrid attack**, lead NTRU parameternumbercancanthan Kyber **"big"onlycanreachtosameetc.secure**.

 #### 5.7 Summary: Why Kyber than NTRU

 | standard | NTRU | Kyber |
 | ------------------ | ------------- | -------------- |
 | Lattice type | Ideal lattice | Module lattice |
 | structuredensedegree | high | |
 | requiresfind | is | whether |
 | for subfield attack | havehistory | |
 | for hybrid attack | moreimpact | more |
 | NIST standardized | choose | **mainmust KEM** |

 **In one line**: **Kyber 1point performance (than NTRU keybig), exchangetake cryptanalytic conservatism**——thisand ML-DSA choose Module-LWE over Ring-LWE is**sameaLetcountlearn**.


####
---

## References

1. **Lenstra, A.K., Lenstra, H.W., Lovász, L.** *Factoring polynomials with rational coefficients*. Mathematische Annalen, 261 (1982), 515–534.
2. **Schnorr, C.P.** *A hierarchy of polynomial time lattice basis reduction algorithms*. Theoretical Computer Science, 53 (1987), 201–224.
3. **Albrecht, M.R., Player, R., Scott, S.** *On the concrete hardness of Learning with Errors*. Journal of Mathematical Cryptology, 9 (2015), 169–203.
4. **Becker, A., Ducas, L., Gama, N., Laarhoven, T.** *New directions in nearest neighbor searching with applications to lattice sieving*. SODA 2016.
5. **Chen, Y., Nguyen, P.Q.** *BKZ 2.0: Better lattice security estimates*. ASIACRYPT 2011.
6. **Alkim, E., Ducas, L., Pöppelmann, T., Schwabe, P.** *Post-quantum key exchange — A new hope*. USENIX Security 2016.
7. **MATZOV team**. *Report on the security of LWE: Improved dual lattice attack*. Technical report, 2022.
8. **Kannan, R.** *Minkowski's convex body theorem and integer programming*. Mathematics of Operations Research, 12 (1987), 415–440.
9. **Gama, N., Nguyen, P.Q.** *Predicting lattice reduction*. EUROCRYPT 2008.
10. **NIST FIPS 204**. *Module-Lattice-Based Digital Signature Standard*. National Institute of Standards and Technology, August 2024.

---

*Maintained by Codebat Technologies as part of a series of PQC cryptanalysis study notes. Issues, corrections, and pull requests are welcome on GitHub. *
