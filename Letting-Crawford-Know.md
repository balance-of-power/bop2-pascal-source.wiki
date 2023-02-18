I emailed Chris Crawford on 01/30/23 to let him know I was porting the Pascal source code to the web. He replied that he would search for any old design documentation he had and answer any questions I might have about the source code.

In my reply I gave Chris an example of some questions that I might have:

> So the area around where I might have questions is probably not "How do you write Pascal code?" (low-level) or "How does the game-play work and what were some of the design decisions made during development?" (high-level, available via your book) but somewhere in the middle level, questions along the lines of "How were design decisions codified in code?" level. For example, things like variable naming and data structures.

> * In the DoFinliz() procedure (PlanMove.p, lines 142-190) there are three variables j, x, y (PlanMove.p, line 144) that are a bit cryptic.
> * Same for the five variables d, j, k, x, y (PlanMove.p, line 194) in the Revolution() procedure (PlanMove.p, lines 192-248).
> * Regarding data structures the question might be around things like the SetHDipAff (init.p, lines 104-117) and SetCDipAff (init.p, lines 119-132) procedures. Both appear to set diplomatic affinity values during initialization and both appear to use the same diplomatic affinity DipAff data structure (though each uses different rows).
> * Also, I've seen some "magic numbers" in the code. Things like dividing initial values by 2 in the InitCountry() procedure (Init.p, lines 53-102) on lines 60 (GP := GP div 2;) and 61 (MilS := MilS div 2; {these are kluges to fix a change in units).

> Again, questions like this might be answered as I dig into the code but right now I don't know.

Unasked, Chris replied soon after with answers to my questions. On 02/01/23:

> First, I’m using the code from BoP2, because I don’t have the code for the first edition of BoP. 

> Second, some background: I used a system in which every country had two actors: the government actor and the insurgent actor. Thus, every calculation was doubled: once for the government, once for the insurgency. This latter was required, I believe, to insure that, should the insurgency defeat the government, it would take over with its own set of values already ready to go. Therefore, I had lots of 2-member arrays. In those arrays, index 1 indicated the government, and index 2 indicated the insurgency. When the insurgency defeated the government, they flipped all their values. There was a single value, LeftPowr, that indicated whether the government was left-wing or right-wing. 

> DoFinliz() calculates whether the government will finlandize to one of the superpowers. 

> j is the index for the government (j==1) or the insurgency (j==2).

> x is obviously mishandled. It looks like a temporary variable, but its value is jerked around crazily. Lines 153 and 155 look meaningless. They look like remnants of some more complex code that I stripped down, but I should have removed those as well. I think it best if you simply remove those two lines. This, after all, is the code that worked.

> y is also a temporary variable, and it appears to be used properly. However, its function in lines 166-167 strongly suggests more complex original code that was stripped down later. 

> Background information: at one point Mindscape urged me to build a multiplayer version in which every country could pursue its own foreign policy. I made some early efforts in this direction, but they entailed considerable additions to the complexity of the code, and I eventually stripped out all that code. My guess is that the nonsense in x and y are fossilized echos of that code that I failed to properly clean up.

On 02/02/23:

> Revolution simply flips the insurgency with the government. Every government attribute is assigned to the insurgency, and every insurgency attribute is assigned to the government, with the exception of the insurgency’s military power, which is reset to 1. 

> d, x, and y are all temporary variables used to hold one of the flipped values before the flip.

> k is simply a country index. Note that we DO show multipolarity here in that each and every country has all the attributes that the superpowers have. I cannot recall exactly where I drew the line between superpower activity and non-superpower activity. 

> j appears to be a treaty index, expressing the support level of a treaty. There are five levels (or degrees) of a treaty. The lowest level indicates no support; the highest level expresses the maximum level of support. 

And on 02/03/23:

> DipAff^^[a,b] is the diplomatic affinity of country a for country b (how much country a likes country b). USA is country #1, USSR is country #2. SetHDipAff sets the diplomatic affinities of the USA towards ten countries at a time. SetCDipAff sets the diplomatic affinities of the USSR towards ten countries at a time. 

> So what you need now is a table of indexes of countries. That can be found in the function InitCountry. There is no simple table; all that information is distributed through the 80 different calls to InitCountry.