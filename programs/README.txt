KEY is one of a b c d e f (the vacua of Table I of arXiv:2011.06600), G2 (the vacuum with G2 symmetry) or so7 (the control, which has a known tachyon and must be refused).

ball/    main certificate. Needs numpy and python-flint (0.9.0 was used).
             cd ball; python3 ball.py KEY
         14 to 74 seconds. Last line: "RESULT OK ...". For so7, OK means that the program refused it.
         input.json: starting points (printed digits), parameters t, phi, s of the lemma, printed level 0 masses.

ball22/  main certificate for g, the vacuum P23715872 of arXiv:2011.08542. Needs numpy, scipy, python-flint and about 7 GB of memory.
             cd ball22; python3 ball22.py KEY                     (keys g, G2, so7)
         Seven to eleven minutes for g, about one minute for the others. Last line: "RESULT OK ...". For so7, OK means that the program refused it.
             cd ball22; python3 second_cert.py g auto             (numerical check for g, about eleven minutes; same program as in check/)
         input.json, points.json: the point, found by a numerical search (nothing about it is assumed), parameters of the lemma, printed level 0 masses.

radii/   second proof. Needs numpy and scipy, and a processor with 80-bit extended precision (x86-64).
             cd radii; python3 explore.py 4 KEY; python3 prepare.py; python3 cert.py KEY auto --eig
         explore.py and prepare.py find the point and the parameters and write points.json; nothing they do is assumed. cert.py is the proof.
         About one minute. Last line: "RESULT ... all levels stable" or "RESULT ... not certified".
         For g: cp ../ball22/points.json points.json; python3 cert.py g auto --eig        (about two minutes)

check/   numerical check. Needs numpy and scipy.
             cd check; python3 second_cert.py KEY auto            (keys G2, a to f; for so7 copy points.json from radii first)
         One to two minutes. Last line: "RESULT 2 ... all levels stable" or "... not confirmed".

tests/   known vacua and gauge invariance. Needs numpy and scipy.
             cd tests; python3 known_vacua.py so8 | n1 | vac KEY        (KEY a to f)
         Under one minute each. Last line: "RESULT ... ok" or "RESULT ... FAILED".

results/ (one folder up) has the outputs.
