# Source Policy — Trusted Domains by Field

**Rule for the agent:** when researching a lesson topic, search and cite only from the domains listed under the relevant field below. In addition to primary research papers, actively leverage trusted educational resources (university course portals/slides, official tool documentations, verified educational portals, verified YouTube lecture transcripts, and blogs from recognized industry experts/personalities). If a claim can't be traced to one of these, either omit it, mark it explicitly as "unverified — practitioner consensus, not a cited source," or ask the user before including it. Preprints (arXiv, bioRxiv) are usable but must be labeled "preprint, not yet peer-reviewed." Wikipedia may be used to orient on a new topic but never as the final citation for a factual claim — trace it back to the primary source.

**Pedagogical & Sandbox Rules:**
- **Note/Lesson Length:** Increase the length of lesson notes and explanations. Avoid overly short, compressed, or dense styles. Make lessons spacious and paced.
- **Analogies:** Use clear structural analogies to explain abstract concepts.
- **Sandbox Creation:** Do NOT automatically build or propose interactive sandboxes. Generate a sandbox only when the user explicitly requests one.

---

## Biology / Medicine
- `pubmed.ncbi.nlm.nih.gov` — primary literature index, first stop for any clinical or biological claim
- `ncbi.nlm.nih.gov` (incl. NCBI Bookshelf / StatPearls) — mechanisms, pathology reference
- `cochranelibrary.com` — systematic reviews, strongest evidence tier for "does X work"
- `nejm.org`, `thelancet.com`, `jamanetwork.com`, `bmj.com` — top clinical journals
- `nature.com` (Nature, Nature Medicine) — high-tier biology/medicine research
- `who.int`, `cdc.gov`, `nih.gov` — public health guidance and institutional data
- `uptodate.com` — clinical reference (subscription, but authoritative for practice guidelines)
- `mayoclinic.org` — trustworthy patient-level explainer, not a primary-research citation

## Sports Science / Training
- `pubmed.ncbi.nlm.nih.gov` (sports science subset)
- `bjsm.bmj.com` — British Journal of Sports Medicine
- `journals.lww.com/nsca-jscr` — Journal of Strength & Conditioning Research
- `acsm.org` — American College of Sports Medicine
- `nsca.com` — National Strength and Conditioning Association
- `scienceforsport.com` — practitioner-level aggregator; useful for application, cite the primary study it references where possible

## Engineering — General / Mechanical / Aerospace / GNC
- `ntrs.nasa.gov` — NASA Technical Reports Server, primary source for GNC and aerospace
- `esa.int` — European Space Agency technical publications
- `arc.aiaa.org` — AIAA journals, incl. *Journal of Guidance, Control, and Dynamics*
- `ieeexplore.ieee.org` — IEEE Xplore, controls/electronics/systems engineering
- `asme.org` — American Society of Mechanical Engineers
- `sae.org` — SAE International, automotive/aerospace standards
- `nist.gov` — measurement standards, materials data
- `ocw.mit.edu` — MIT OpenCourseWare, strong for fundamentals and worked derivations

## AI / ML
- `arxiv.org` — preprints; **always label as pre-peer-review**
- `proceedings.neurips.cc`, `proceedings.mlr.press` — peer-reviewed conference proceedings (NeurIPS, ICML)
- `paperswithcode.com` — benchmarks tied to papers
- `anthropic.com/research`, `openai.com/research`, `deepmind.google/research` — primary lab sources
- `aiindex.stanford.edu` — Stanford AI Index, trend/benchmark data
- `huggingface.co/blog` — practical/tooling reference, not primary research
- `docs.anthropic.com` — official product/API documentation

## Mechanics / Physics
- `feynmanlectures.caltech.edu` — canonical, freely available derivations
- `ocw.mit.edu` — course-grade rigor on fundamentals
- `nist.gov` — measurement/constants reference
- `aps.org` — American Physical Society journals

## Software Engineering / Coding Practice
- Official docs for the language/framework in question (e.g. `docs.python.org`, `docs.github.com`)
- `dl.acm.org` — ACM Digital Library, peer-reviewed CS research
- `martinfowler.com` — widely-cited practitioner authority on software design
- `simonwillison.net` — primary voice on AI-assisted coding practice specifically

## Molecular Biology / Biochemistry / Genetics
- `ncbi.nlm.nih.gov/pmc` — PubMed Central, full-text primary papers
- `cell.com` — Cell Press journals (Cell, Molecular Cell, Cell Reports)
- `pnas.org` — Proceedings of the National Academy of Sciences
- `embopress.org` — EMBO Journal
- `jbc.org` — Journal of Biological Chemistry
- `rcsb.org` — RCSB Protein Data Bank, actual 3D structures
- `uniprot.org` — protein sequence/function database
- `genome.gov` — NHGRI, genomics reference
- `nature.com/nsmb` — Nature Structural & Molecular Biology

## Neuroscience
- `jneurosci.org` — Journal of Neuroscience
- `nature.com/neuro` — Nature Neuroscience
- `cell.com/neuron` — Neuron
- `alleninstitute.org` — Allen Institute for Brain Science, open atlases and data
- `nimh.nih.gov` — National Institute of Mental Health
- `brainfacts.org` — public-facing explainer backed by the Society for Neuroscience, good for orientation

## Chemistry / Materials Science
- `pubs.acs.org` — American Chemical Society journals
- `rsc.org` — Royal Society of Chemistry
- `nature.com/nchem`, `nature.com/nmat` — Nature Chemistry, Nature Materials
- `webbook.nist.gov` — NIST Chemistry WebBook, reference data
- `matweb.com` — materials property database (practical reference, not peer-reviewed)

## Pharmacology / Drug Development
- `fda.gov`, `accessdata.fda.gov` — regulatory primary source, approvals and labels
- `ema.europa.eu` — European Medicines Agency
- `clinicaltrials.gov` — trial registry, primary source for trial design and results
- `nice.org.uk` — NICE guidance and decision problem frameworks
- `pharmrev.aspetjournals.org` — Pharmacological Reviews (ASPET)
- `go.drugbank.com` — drug mechanism/interaction database

## Mathematics
- `arxiv.org` (math section) — preprints; label as pre-peer-review
- `ams.org` — American Mathematical Society journals
- `ocw.mit.edu` — course-grade derivations
- `mathworld.wolfram.com` — reliable for definitions and reference, not for open research claims
- `projecteuclid.org` — math and statistics journals

## Cybersecurity
- `nvd.nist.gov` — National Vulnerability Database
- `cve.org` — CVE program, canonical vulnerability records
- `owasp.org` — OWASP standards, guides, and top-10 lists
- `cisa.gov` — CISA advisories, primary US government source
- `sans.org` — SANS Institute research and training material
- `usenix.org` — USENIX Security conference proceedings, peer-reviewed
- `krebsonsecurity.com` — reputable investigative journalism; treat as secondary reporting, not a primary technical source

## Cross-Domain
- `scholar.google.com` — a search layer to locate primary sources, not a citation itself
- `.gov` / `.edu` domains generally — default toward trusting, verify author/department where it matters
- `jstor.org` — humanities/social science primary literature

## Educational & Tool Documentation Sources
- `ocw.mit.edu`, `coursera.org`, `edx.org` — verified university course portals
- Official tool repositories and documentation portals (e.g., `vina.scripps.edu` for AutoDock Vina, `pymolwiki.org` for PyMOL, `openbabel.org`)
- Teaching/learning resources from academic departments (e.g., `.edu/courses` or `.edu/departments` class materials)
- Verified blog posts and newsletters by flagship tool authors or recognized field practitioners (e.g., official lab blogs)
- Verified YouTube transcript resources from official academic channels (e.g., MIT, Stanford, or recognized biophysics researchers)

## Demote or exclude
- SEO content farms and unattributed "explainer" blogs with no named author or citations
- Forums (Reddit, Quora) — fine as a pointer to practitioner sentiment, never as a factual citation
- Wikipedia — orientation only, trace every factual claim to its underlying source before citing
- ResearchGate self-uploads — variable peer-review status, verify against the journal of record instead

---

## When a lesson hits a domain not on this list

Don't guess at credibility in the moment, and don't silently fall back to general web search. Run this procedure once, then permanently extend this file so the next lesson in that domain doesn't repeat the work.

**Procedure:**
1. Identify the field's flagship peer-reviewed journal(s) — the ones practitioners in that field would name first.
2. Identify the field's governing professional body or institution (an association, society, or standards organization).
3. Identify a relevant `.gov` or `.edu` regulatory/standards source, if the field has one.
4. Identify one major open preprint server or public database, if the field has one.
5. For every candidate domain, verify it has a named editorial process, named authors, and institutional backing — not just polished formatting.
6. Present the shortlist to the user for approval before treating it as trusted.
7. On approval, append it to this file as a new category in the same format as the ones above, so it's covered permanently.

**Prompt template to run (adapt `[FIELD]`):**

> I need trusted sources for [FIELD], which isn't in my current source policy. Find:
> 1. The 2–4 flagship peer-reviewed journals practitioners in [FIELD] cite most
> 2. The main professional association or governing body for [FIELD]
> 3. Any `.gov` / `.edu` regulatory or standards body relevant to [FIELD]
> 4. One major open preprint server or public database used in [FIELD], if one exists
> For each, confirm it has a real editorial/peer-review process and named authorship before including it. Return a shortlist with one line per source explaining what it's good for, and flag anything borderline instead of including it by default.

---

*This list is a starting policy, not exhaustive — extend a category using the procedure above whenever a lesson needs a field not yet covered.*
