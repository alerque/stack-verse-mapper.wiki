The ranking algorithm as discussed at [#9](https://github.com/alerque/stack-verse-mapper/issues/9)

 1. **SPEC**: The best post specificity score, calculated as the difference between the reference and query as follows. We calculate these scores for each reference in the post, with the lowest score being the best.

    `SPEC = ( abs( ref.start - query.start ) + abs( ref.end - query.end ) ) / 2`

 2. **APS**: The Adjusted Post Score, as follows. We use a logarithm so that high SPEC scores are distinguished more effectively. All verse ranges will be given an APS between 0 and 180, with higher scores being better.

    `APS = 180 - 25 * ln( SPEC + 1 )`

 3. **TDRHP**: Total Distinct References Hit in Post: a raw count of distinct hits of the query to the references in a Post. The more hits (whether direct or not), the more relevant the Post is to the query, as more mentions of the queried reference occur. The hits are worth two each for questions, so if a question and its answers would be otherwise identically ranked, the question will instead be ranked higher.

    `TDRHP = min( post.TDRHP, 10 ) * ( is question ? 2 : 1 )`

 4. **TDRHS**: Total Distinct References Hit in _Set_: Like TDRHP, this is raw count of distinct hits of the query to the references in a Set (the Parent Question and its Answers). The more hits (whether direct or not), the more relevant the Set is to the query, as more mentions of the queried reference occur. (Note that every Q&A in any particular Set will get an equal value here, but will help to rank Q&A’s in the Set higher than Sets with less hits):

    `TDRHS = min( post.TDRHS, 20 )`

 5. **TAG**: Question tags match book reference; any Q & A in the Set gets 5 if a tag matches the query:

    `TAG = tag matches ? 5 : 0`

 6. **QTH**: Question Title Hit, also a flat rate but only for questions which have a reference which matches the query

    `QTH = question title hit ? 5 : 0`

 7. **FPS**: Final Post Score, in the range of 0 to 230 (220 for questions due to a lower TDRHP multiplier).

    `FPS = APS + TDRHP + TDRHS + TAG + QTH`