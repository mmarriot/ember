# Changelog

What changed for people who use Ember (called evd before 0.2.0). The bundle format has its own version number
(`docs/format.md`).

## 0.2.0 (unreleased)

The first version for CMS users other than its authors. One command turns a CMS file into a bundle that you open in
the viewer.

### Renamed

The project is now called **Ember**. The other entries for this version use the new names.

| what | before | now |
|---|---|---|
| the project | evd | Ember |
| the command (pip script, single file, `python3 -m`) | `evd` | `ember` |
| the Python package | `evdtools` | `embertools` |
| bundle files | `.evdb` | `.ember` |
| environment variables | `EVD_SITE_DIR`, `EVD_SITE_URL`, `EVD_SERVICE_DIR`, `EVD_USER`, `EVD_BIN_DIR`, `EVD_DEBUG`, ... | `EMBER_SITE_DIR`, `EMBER_SITE_URL`, ... |
| the provisional CMS site | `cms-evd.web.cern.ch`, `/eos/project/c/cms-evd/` | `cms-ember.web.cern.ch`, `/eos/project/c/cms-ember/` |
| the repository and documentation | `github.com/mmarriot/evd`, `mmarriot.github.io/evd` | `github.com/mmarriot/ember`, `mmarriot.github.io/ember` |
| files the command writes | `evd_nano.root`, `evd-cmsRun-*.log`, ... | `ember_nano.root`, `ember-cmsRun-*.log`, ... |

What still reads the old names:

- Bundles ending in `.evdb` are still bundles. The viewer opens them (links, the site's lists, local files), and the
  command reads them (`inspect`, `validate`, `publish`), lists them, removes them and expires them. Publishing a name
  that exists as `.evdb` replaces it with `.ember`, and a link to the `.evdb` file then opens the `.ember` one.
- The format is unchanged. Its magic bytes (`EVDB`) and the header's `schema` (`evd/1`) keep the old name.
- The viewer keeps its browser-storage keys (`evd.theme`, `evd.recent`, ...), so your settings and Recent list stay.

The old environment variables are not read any more: set the `EMBER_*` ones instead. A command, or `deploy.sh`, stops
with a message while an old one is set without its new name. `deploy.sh` links `bin/evd` to the new `bin/ember`.

### Added

- **Viewer, for every CMS group** (from a study of how HGCal, reco, EGamma, JetMET, Tau, Muon, Tracking/BTV, analysis
  and truth-graph people would use it):
  - the selection's card opens with the answer: one name per object ("Jet 1 · pT 46 GeV · η 0.606", collection on a
    second line, numbered from 1), a truth block built only from CMSSW associations (each part's match, purity and
    completeness labelled, never a combined verdict), and the object's physics from the profile's column groups
    (`inspectGroups`): e/γ identification, impact parameters, secondary vertex flight, b-tags, PUPPI weights, MET and
    its angle to the jets, tau decay modes by name;
  - X opens a choice of the parts' matches when the object has none of its own, and "Go to truth (X)" is a button;
  - a truth particle's card gives its kinematics, its vertices and their process, every level flag, and physics read
    from the graph alone (bremsstrahlung, conversions, τ decays, b and c hadron flight and the secondary vertex matched
    to it), each documented in `docs/truth.md`;
  - the Truth tab opens on the hard process and the particles in the view, and searches the truth by name, pdgId,
    level and process; the colour key has a level picker ("generator particle", "entered the calorimeter", ...);
  - a title in the view (data or simulation, run, lumi section, event, the physics objects), a hint line on a first
    visit, and one-click ticks for a kind or a part of the detector;
  - "Save picture…" makes a figure: the view with the CMS label, a caption and the colour key over it, every part
    editable in a preview (retyped, renamed, left out, dragged) and remembered for the next picture; as PNG (saying
    where it comes from), SVG (text as text) or to the clipboard;
  - the truth colours group by class too, one colour each: collision (signal or pile-up), signal process or
    underlying event, τ decay (hadronic or leptonic); and by parton jet or τ, one colour per particle. The link keeps
    the grouping;
  - the event box takes run:lumi:event and finds objects ("jet pt>50"); another data set opens on the same event;
  - clicking a hit shows the hit, with its particles' simulated (deposited, not calibrated) energy.
- **Converter:** e/γ identification and HGCal shower shapes, impact parameters to the leading vertex and the beam line
  with their uncertainties, secondary vertex flight, vertex errors, and the profile hints `inspectGroups`, `missing`
  and `labelWithout`; `--events` takes run:lumi:event and `--events-file` a list.
- **The `ember` command.** `ember FILE.root` turns a NanoAOD file, or a CMSSW reconstruction file or MiniAOD, into a
  bundle (see below for how). `ember list` and `ember rm` manage what you published to a site. `-o FILE.ember` writes
  the bundle to a file of that name.
- **User areas** on the site (`data/u/<login>/`). A bundle expires 30 days after it was last published; the site's
  cron job runs `ember clean` to remove it.
- **RelVal campaigns** for `ember sync`, for shared samples: `ember sync` makes the NanoAOD of reconstruction files
  before it converts them.
- **Packaging:** `pyproject.toml`, so that `pip install` gives you `ember`, and `tools/build_zipapp.py`, which builds
  `ember` as one file that runs in any CMSSW environment.
- **Viewer:**
  - a data set chooser, which lists your own files (My files), the data sets you opened recently (Recent), and the
    site's shared groups;
  - a start panel, shown when the site has no data yet;
  - a panel that says why a link did not open;
  - a share pop-up that shows the link and what it opens.
- **The whole detector from a reconstruction file.** `ember FILE.root` now also writes, with the release alone: the
  PF candidates (with their PUPPI weight and the rows of their track, GSF track, muon, electron and photon), the CHS
  jets, the HPS taus, the GSF tracks, every primary vertex (with its truth match), the tracks' MTD time, and the muon
  system's segments and GEM and RPC rechits. Electrons, photons and muons point at their superclusters and tracks.
  For each CMSSW branch that adds more (every calorimeter and MTD rechit, the hits of tracks, the tracks of vertices,
  the PF candidates' TICL candidates and PF clusters, jet and tau constituents, b-tags, the DT and CSC rechits and the
  chambers), the configuration uses its producers when the release has them, and says which branch to merge when it
  does not. Presets "All vertices", "Track time" and "What PUPPI removed".
- **Viewer:** the PF candidates are the root of the "candidate type" colours (`view.colourRoot`), so that the whole
  detector, not only HGCal, takes its candidates' colours: always in Run 3, and in Phase 2 once they hold the TICL
  candidates (the branch `nanoaod-pfcandidate-links`); until then the TICL candidates stay the root.
- **Converter:** `optional` relations (left out when a file lacks their index column), a `counts` relation without a
  list (children stored in their parents' order), and presets that keep only what the bundle has.
- **Bundles** record the CMSSW release that wrote their input (`source.cmssw`), and the version of the converter.
- **Documentation:** a tutorial, how-to guides, the command reference, the CMSSW side, hosting, a page of
  questions, and the planned work (every hit and every object, the CMS site, a CMSSW external, example events).
- **Vertices:**
  - colours with a meaning, instead of one per row: the leading primary vertex (the one CMSSW takes for the hard
    scatter) near white (near black in the light theme), the other primary vertices small in pile-up's grey, the
    secondary vertices rose (display hint
    `colourBy: "leading"`; `fixedColour`, with the viewer's colour per theme for the kinds `vertex` and
    `secondaryVertex`). With "All vertices", the hard scatter's tracks stand out from pile-up's. Bundles converted
    before keep their colours until converted again;
  - in the Truth tab, a collision's name and a vertex's process select it: the view goes to it, and its card answers
    first which reco vertex holds it, with purity, completeness and distance, then whether it is the leading vertex,
    merged or split, and where it is. The vertices of a collision at one position count as one place, as reco sees
    them: a collision's point (the generator writes a collision as many vertices at one point, and short-lived
    particles decay there), a b hadron's decay with the resonances that decayed there. One of the generator's steps
    stands for its collision in the card, X, the Truth tab and the view's label ("Truth · signal collision").

### Changed

- **Viewer:**
  - The Truth tab is built around the event's truth graph: chips choose the truth levels it shows (hard process, b /
    c hadron, τ visible, reconstructable, entered the calorimeter, generator particle), each in its colour, and
    particles at no level shown are skipped. The event hangs from its collisions: the signal collision ("p p, 14
    TeV") with its hard scatter open (`t → b W⁺`, `W⁺ → s̄ c`) and its underlying event folded, then pile-up, one
    folded collision each, the hardest first. A click on a particle's name selects it (the card, the view's
    highlight); its tick keeps it drawn, so several can be drawn and one looked at without losing the others, and
    "tick all · untick all" does a particle with everything below it. **3D particle only | + descendants** says what
    the view draws of them, and how many of them the truth particle cut hides ("draw all" sets it to 0). Every group
    of daughters has its vertex above it with its process (decay, bremsstrahlung, conversion, …), also those listed
    "▸ N below". The search reads names typed on a plain keyboard (`pi0`, `e-`, `gamma`) and lists the signal
    collision's matches first. The lists are folded under Details, and the truth coverage is in the Metadata tab. The
    old hard process box and truth graph browser are gone.
  - What the view draws for the picked truth particles: with **particle only**, each one's line, its two vertices, and
    only its own hits and reco matches; with **+ descendants**, those of everything below it; with several picks, the
    hits and reco of all of them (was the last one's). The vertices are drawn even with the Vertices collection
    unticked, as rings of one neutral grey over the lines; the lines are thin with an edge of the background's colour,
    and the selected one's halo is one pixel (was a wide band that hid the lines beside it). The truth particle energy
    cut now hides the descendants below it (they were drawn whatever the cut); the picks stay drawn. The reco objects
    lit are those whose best truth match is a pick or below one: a photon from an electron's brem no longer lights the
    electron's cluster and track. A truth particle's card gives the distance from where it was made to its last vertex
    ("decays where it was made (0 cm)" for a top quark), and its label sits in the middle of its line.
  - The selection's card answers first and keeps the evidence under one fold, **More** (remembered, and built only
    while open: each part's truth, column groups such as the e/γ ID, the pair's bars, every association, all
    columns). A reco object's truth is its match, where that particle comes from ("from ρ⁰ decay") and two bars,
    purity and completeness, then the rest of its particle only when it is split, and the particles it merges; a kind
    without an associator shows its track's (or its one cluster's) match with both bars. Its numbers are small
    tiles; its chain is for moving through, without truth tags. A truth particle's card says what was reconstructed
    from it per detector (the kind compared there, its largest holders from 5%, "merged", the hits it left), then
    where it was made and where it ended; its lineage is one line under its name, "t → W⁻ → e⁻", as the Truth tab's
    tree has the rest. The longest cards (a trackster, a TICL candidate, an electron) went from over 1,400 px to
    under 720.
  - A truth particle has one name everywhere, by its pT and η, "e⁻ · pT 39.4 · η 1.22": its card (no row number), the
    chips, its label in the view, the colour key and the Truth tab's tree (whose rows gave its energy). It was named
    by its energy next to calorimeter objects. A truth vertex is named by what happened there, "B⁰ decay · 3
    charged" (was "decay 208"), a generator step by its collision ("hadronization · signal collision", was "g
    hadronization").
  - A truth electron, positron or photon that reached the calorimeter is drawn to where it entered it, when its last
    vertex with daughters is no earlier (a vertex of its shower): an electron's line was bent towards a positron
    annihilation tens of cm off its path.
  - A simulated event's title starts "MC" (was "SIMULATION"); a truth particle's card is headed "truth", its lineage
    no longer repeats the particle, and a truth vertex's card names its reason ("hadronic inelastic", not 11).
  - The side panel's tabs are **Reconstruction · Truth · Metadata** (were Collections, Truth, Event). In
    Reconstruction, the parts keep the bar's order: the part looked at is open and highlighted instead of moving to
    the top.
  - In collision events, what the next reconstruction step leaves out is hidden: HGCal hits in no layer cluster, ECAL
    and HCAL hits in no PF cluster, layer clusters in no trackster. A chip on the collection's row (**in clusters**
    or **in tracksters** | **all**) shows them. Test-beam bundles show them.
  - The menu is the **⚙** button, and the theme has its own **☀ / ☾** button in the top bar.
  - The selection owns the view: it is framed in the part the card leaves free (also for links, X and F),
    everything unrelated fades by the same amount (cones, MET and outlines too), a selected line has a halo, and
    labels keep off the card.
  - Around a selection, the rest of the event is dimmed, faint (the default) or hidden, as chosen with **Others** on
    the view or `H`, and remembered in the browser; hidden, a picture shows only the selection, its parts and its
    truth. The selection is drawn in front of the rest, so a faded block nearer the camera never covers it.
  - The side panel lists every part of the Look at bar in one **Collections** tab, in the bar's order, the part looked
    at open and first (Physics and Detector were two tabs); a collection the view does not draw is muted, and a
    kind's "only" and a row's ⋯ show where the pointer is.
  - A part of the detector draws the physics objects only as an overlay ("Physics overlay"); a selection still draws
    its own.
  - Truth colours go to the particles that matter in the view (the selection's, else by simulated energy in that part
    of the detector, else by pT), and the key says which rule is in force. Violet is only for truth and dashed only
    for simulation; "no truth" became "no CMSSW associator", "not matched" or "no simulated energy".
  - Truth particles are named by pT and η next to physics objects and by energy next to calorimeter ones; generator
    copies are one line in the lineage.
  - ↓ / ↑ step through what an object is made of (a jet's PF candidates, not its tau), and say on the view what they
    draw. The pair view draws split-off showers as faint rims. A TICL candidate shows its candidate trackster's pair,
    titled as the trackster's.
- **Converter:** jets without corrections are named so ("AK4 PUPPI (raw, no JEC)"); muons start at their track's
  reference point and jets at their own vertex; Phase 2 track hits are named after the Inner and Outer Tracker.
- **Removed:** Live (following a growing data set), which did nothing for a data set that does not grow.
- **A viewer of CMS events and their truth graph.** The README, the documentation and the command describe Ember as
  a viewer for reconstruction and truth studies, of the event and of CMSSW's truth graph. The name and the
  `embertools` package stay.
- **Ember has no CMSSW package of its own.** The development package `Fireworks/EventExport` and its presets, and
  the `NANO:@EVD` flavour that was to replace them (never merged), are dropped: `ember` writes its own cmsRun
  configuration (below). The `cms` and `hgcal` profiles still convert the files they made.
- The converter is three to four times faster. It compresses the records on several threads, at level 4, and
  decompresses the input on the same threads. The content of a bundle, once decompressed, is unchanged.
- The site's location is set in one place (`embertools/site.py`), and `EMBER_SITE_DIR`, `EMBER_SITE_URL` and
  `EMBER_SERVICE_DIR` override it. `service/` has no personal paths.
- `python3 -m evdtools from-nano` is now `ember convert` (`from-nano` still works).
- The viewer's tour takes under a minute per event of the whole detector, instead of about two: 10 steps instead of
  14, shorter captions shown for less time, and shorter visits of the leading objects.
- **One source per kind of object.** Of a file with both SoA and legacy objects of a kind, the converter writes only
  the preferred source (profile `prefer`); before, it wrote both and the viewer hid one. A ttbar event of the `cms`
  profile is about half the size at 0 pileup (84 MB for 50 events, now 43 MB) and 30% smaller at 200 pileup. Other
  objects of a kind are kept: CHS jets and PF MET (hidden, as before), CLUE3D tracksters. Until the DetId relations,
  HGCal superclusters lose the link to their hits in such files (it points at the legacy hits). The viewer opens older
  bundles as before, minus their legacy copies (the "Other reconstruction paths" in the layer list).
- **`ember` writes its own cmsRun configuration.** For a reconstruction file (Phase 2 or Run 3, data or simulation),
  `ember FILE.root` writes `ember_cfg.py` from the modules of your release, runs it, and converts the result: no
  `NANO:@EVD` is needed. The configuration has what the input and the release have (HGCal and calorimeter hits,
  layer, PF and super clusters, tracksters, TICL candidates, tracks, physics objects, and the hits of every cluster
  once the release has the cluster-hits tables), lists what it left out, and is kept with `--config FILE.py`. `--pat`
  takes the physics objects from PAT and standard NanoAOD instead, at a cost. A MiniAOD gets standard NanoAOD.
  With the truth-graph NanoAOD tables in the release and the graph in the file (Phase 2 RECO and FEVT), the bundle
  has the truth graph, the simulated energy of each particle in each hit, and the reco ↔ truth matches: read from
  the file's own association maps when it has them, else made by the associators (`--no-truth-associators` leaves
  them out).
- **CMSSW_20_1_0_pre6 is the release to use.** All the CMSSW branches are merged into one branch for it,
  `mmarriot:nanoaod-reco-tables-all-pre6`, which also holds the truth pull requests merged after pre6
  (cms-sw/cmssw#52451 and #52502). The header of `ember_cfg.py` names it. `truthgraph-nano-tables` alone now needs a
  release with #52451 (CMSSW_20_1_0_pre7 on).
- **`ember FILE.root` writes `NAME.ember` here**, to drop on the viewer at https://marriot-evd.web.cern.ch (nothing is
  uploaded). It publishes to a site only when one is set (`--site` or `EMBER_SITE_DIR`).
- **Standard NanoAOD and NANO:@HGCAL open directly**, and `--profile auto` (now the default) picks the profile that
  draws the most of a file. New profiles `phase2`, `run3`, `reco`, `nano` and `truth`; the converter derives calorimeter
  cell sizes from the DetId, splits tables by DetId bits, finds a cluster's hits by DetId (which gives HGCal
  superclusters their hits back in these files), and reads NanoAOD singleton tables.
- A bundle without truth (data, standard NanoAOD) no longer opens a truth and reco pair.
- **The truth and reco pair compares one branch, per detector.** Selecting a truth particle shows that particle and
  everything below it (not its siblings or the generator particle above it; a particle inside another's shower, which
  has no hits of its own in the file, shows that shower's, and says so), and in each detector the reco kind
  the associator matches there (HGCal tracksters, ECAL and HCAL PF clusters, tracks) with its best matches. A detector
  without an association (HF, HO) is shown, not compared; PF candidates, jets and TICL candidates open no pair. The
  card names each energy: simulated (not calibrated) or rechit. Before, with PF candidates as the colour root, no
  candidate was ever found and every hit showed as "split off".
- **Ember derives no truth.** HGCal layer clusters no longer take the particle with the most simulated energy in
  their hits: like every kind without a CMSSW associator, they show their gap. The Truth tab compares each particle
  per detector (a barrel electron with its ECAL cluster, not as "not reconstructed").
- **The card's chain reads one branch at a time.** What an object is made of goes down each branch to its hits before
  the next (a jet: PF candidates, TICL candidates down to the HGCal hits, then tracks down to the track hits), each
  step indented under the last step that holds it, and a kind held by several steps says "also via" the others.
  Before, the branches were interleaved by depth. Jets and taus, which share PF candidates, no longer hold each other.
- **The side panel lists each part's kinds from the top down**, in an order the profile states (`order`): candidates,
  their tracksters, layer clusters, hits. Bundles converted before keep their order until converted again.
- The TICL kinds say what they are (display hint `doc`, behind the kind's **i** and on the chain's steps): tracksters,
  linked tracksters, and the candidate tracksters, one per TICL candidate (layer "One per candidate", was "Of the
  candidates").

### Fixed

- **Viewer:**
  - The card no longer lists a match's own ancestors as particles it merges ("also best match of K̄⁰ · K⁰S" on the
    track of the K⁰S's π⁺: the associator matches a particle with everything below it), nor marks a b quark's
    tracks as merged into its own pions, nor lists objects holding 0% of a particle as "★ its best".
  - Messages are readable: they took the ⓘ button's 15 px width and showed one word per line.
  - run:lumi:event in the event box read the lumi section as the event number.
  - "only" on a kind drawn for the selection (track hits) left the view empty.
  - Truth colours no longer go to beam remnants in the forward region, which left HGCal and the tracker grey.
  - Opening another data set changes the page in one step, once its first event is read. Before, the address and the
    share link could name the new data set with the previous one's event and selection while it loaded, and a new data
    set whose first event could not be read left the previous event on screen under its name.
  - A bundle whose event records point outside their tables is refused with a message, instead of drawing wrong
    objects or freezing the tab.
  - A link whose event is not a number (`e=abc`) opens the data set at its first event, instead of showing no event;
    a selection that is not a row (`s=Tracks:-1`) is ignored, instead of selecting a row that does not exist.
  - Reading a run's tables is tried again after a network error (test beam data).
  - Pressing R with nothing drawn, and a dropped file during the tour, no longer leave the replay's or the tour's
    drawing on.
- **The command:**
  - HCAL cells are as deep as they are in the geometry. Their depth was measured along the line from the origin and
    drawn radially (HB) or along z (HE), so the depths of a barrel tower overlapped by up to 16 cm at |η| 1.3 and the
    outer one ended 40 cm past the barrel; HE cells were up to 15% too deep. Convert a bundle again to fix it (the
    legacy `calo` profile, which reads the earlier export's thickness column, is unchanged).
  - `ember step3.root --events ... --max-events N` finds the events anywhere in the file.
  - `ember validate` reports a damaged record and goes on to the others.
  - `ember list` and `ember rm` run without numpy (before `cmsenv`); a command that needs it says to run `cmsenv`.
    The single-file `ember` says when the Python is too old.
  - A profile with a missing key says which, and where. A missing `--run-info` file stops the conversion before it
    starts.
- **The site:** a sync pass that runs for hours keeps its lock; campaign globs may use `?` and `[...]`; a campaign's
  `"max_events": 0` means all events; `deploy.sh` stops when a copy or the build fails, instead of going on to remove
  the assets that the page still loads.

## 0.1

The development versions before the `ember` command. They had the converter (`python3 -m evdtools from-nano`), the
profiles for HGCal, the whole detector, cassette tests and test beam, the bundle format (version 1), and the viewer.
