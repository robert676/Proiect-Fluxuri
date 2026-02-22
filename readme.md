Tema proiectului este analiza relației dintre Produsul Intern Brut (PIB) și rata inflației în 8 state membre ale Uniunii Europene, în perioada 2010–2023.

Domeniul proiectului: date economice (macroeconomie).

Datele provin din două surse prin API:

API World Bank – indicator NY.GDP.MKTP.CD (PIB, dolari SUA curenți)

API World Bank – indicator FP.CPI.TOTL.ZG (rata anuală a inflației, %)

Datele sunt colectate în format JSON prin request HTTP și prelucrate în Python.

Unitatea de analiză este:

Țară × An

Această unitate a fost aleasă deoarece ambii indicatori (PIB și inflație) sunt disponibili anual la nivel național, ceea ce permite îmbinarea directă a celor două surse de date.

Există o relație statistică între nivelul PIB și rata inflației în țările analizate?

Dimensiunea economiei influențează nivelul inflației?

Ipoteză

H1: Există o relație statistică între nivelul PIB și rata inflației.

Se presupune că variațiile dimensiunii economice pot fi asociate cu modificări ale ratei inflației.