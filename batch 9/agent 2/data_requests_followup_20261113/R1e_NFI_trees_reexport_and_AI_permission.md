# R1e — Reply to Michael: tree layer re-export, two technical questions, and AI-processing permission

**Status:** draft, nothing sent.
**Purpose:** one email covering the receipt of the extract, the missing tree layer, two data questions, and a request to process the extract with software assistance.

---

**Subject:** Re: NFI ground plot data — receipt, one file missing from the export, and a processing question

Dear Michael,

The ground-plot package arrived and I have started the structural checks. Logging the receipt as the agreement requires: **accessed 2 December 2026, 10:46 PST**, cited as National Forest Inventory. 2026. *Canada's National Forest Inventory – ground-plot data, version 5.0.* Thank you for moving this through review.

**1. One file did not come through, and it is the one the analysis depends on.**

The bundle's own README records: *"Could not retrieve file: all_gp_trees.zip."* Eleven layers were requested and ten arrived — disturbance, treatment, soil, woody debris, ecological species, microplot, shrubs, stumps, origin and climate. The tree layer is the only one carrying per-tree component biomass, so without it I cannot compute aboveground biomass stock or change at all. Could the export be re-run for `all_gp_trees.zip` for the same jurisdiction scope and the same rounded-coordinate treatment? Everything else in the bundle looks correctly delivered, so I suspect a single transfer that failed rather than a scope problem.

**2. Alberta coordinates — one clarification, because it changes how I handle the file.**

The README states that exact plot coordinates are not available in Alberta and that the Alberta coordinates "may appear exact" but have been modified to protect the true location. The approval message describes rounded coordinates as UTM easting and northing ending in four zeros. Those two statements leave an ambiguity I would rather resolve than guess at: **for Alberta records, are the coordinates rounded to the same ±10 km grid as other jurisdictions, or are they displaced by an arbitrary offset that preserves nothing of the true location?** The practical consequence is narrow but real — I assign plots to terrestrial ecozones from their coordinates, and if the Alberta values are an arbitrary displacement rather than a coarsened true position, plots near an ecozone boundary may be assigned to the wrong ecozone. If those records cannot support ecozone assignment, I will report Alberta separately at the national level rather than infer a zone for them.

**3. A version note, for the record rather than as a request.**

The README in the bundle lists the ground-plot data dictionary up to v5.3 (2023) and the ground-plot data citations up to v4.0 (2024), whereas your email and the data use agreement both specify ground-plot data **version 5.0** for requests fulfilled in November 2026 or later, and a data dictionary at **v5.3.2**. I will cite v5.0 and v5.3.2 as instructed. I mention the difference only so it is on the record in case the README is regenerated.

**4. A processing question, which I would rather ask than assume.**

To do the compilation I use a software assistant to help me write and check the analysis code. Being concrete about what that means, because the confidentiality clause is not vague and I do not want to interpret it in my own favour:

- The raw extract is **not redistributed, published, posted, or shared** with anyone, in any form.
- Only **derived aggregates** would appear in the paper — national and terrestrial ecozone stock and change with uncertainty, and the code that produces them.
- Plot and tree identifiers would be replaced by salted hashes, so records stay linkable across measurement years without carrying real identifiers.
- Coordinates would be read only to assign an ecozone and then discarded; **no coordinate ever appears in an output.**
- Raw records are not stored in the project's records or repository, and are deleted from working storage when the compilation is finished.

The part I cannot decide for you is the one that matters: processing involves passing the extract through a commercial software service, and I cannot make a guarantee to you about that service's retention or use of what it processes. If that is not acceptable under the agreement, the alternative is straightforward and costs little: I can strip the extract to a reduced form before any processing — ecozone code, measurement year, species, and biomass components only, with **no coordinates and no plot identifiers at all** — and work from that instead. A reduced extract of that kind still supports every aggregate the paper needs.

So my question is the narrow one: **is processing the extract with software assistance, under the measures above, acceptable — and would you prefer I use the reduced extract without coordinates and identifiers in any case?** I am happy to be told no, and if there is a form or wording your office requires for this, I will use it.

I will hold the compilation until I hear back, and the ground-plot part of the paper stays unwritten until then. The RSE matter is separate and I am grateful it is being looked at.

With thanks,

Amin Abaee
Independent Researcher, Tehran, Iran
ORCID 0000-0002-0019-1842
