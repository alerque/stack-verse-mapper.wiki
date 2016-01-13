The ranking algorithm as discussed at [#9](https://github.com/alerque/stack-verse-mapper/issues/9)

 1. **The Base *Post* Score** calculation is the one *best* single hit "Verse Range Score" (VRS) calculation as you have above:

    VRS = abs( ref.start - query.start ) + abs( ref.end - query.end ) / 2

 2. A beginning tally of the best **Final Post Score** (FPS) where lowest is still best adds 1000 points to use for other subtractions:

     FPS = VRS + 1000;

 3. **Total Distinct References Hit in Post** (TDRHP); higher is better as more mentions of a hit reference occur, with higher maximum for Questions (so Q’s score lower than A’s for equal hits) and a higher weight for more hits in a Question. Here, it will subtract up to MaxValue hits worth, giving individual post with more hits added weight:

    Q ? MaxValue = 100 : MaxValue = 50;  
    Q ? TDRHP = 1.1 x TDRHP;  
    FPS = FPS – min(TDRHP, MaxValue);  

 4. **Average of raw VRS of All Hits in Post** (AVRS); lower is better as it will subtract more, with higher maximum subtraction for Questions (so Q’s score lower than A’s for equal hits). Perfect scores of 0 across all Hits subtract MaxValue, too high (getting negative numbers) subtracts nothing. This helps weight the hits if there are *more* references that are *exact* matches within the post.

    Q ? MaxValue = 200 : MaxValue = 100;  
    FPS = FPS - max([MaxValue – AVRS], 0);  

 5. **Total Distinct References Hit in _Set_** (TDRHS), higher is better as more mentions of the reference occur across the whole related Set. Will subtract up to 150 hits worth from the whole set (note that every Q&A in any particular Set will get an equal value here, but will help to rank Q&A’s in the Set higher than Sets with less hits):

    FPS = FPS - min(TDRHS, 150);

 6. **Question tag matches book reference** for any Q & A in the Set gets flat 200 off for all Q or A's in that Set:

    FPS = FPS - 200;

 7. **Question has a hit in the Title**, also a flat rate but only for Questions:

    FPS = FPS - 250;