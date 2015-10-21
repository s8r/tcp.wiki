Different maps of the UK exist for different administrative purposes.

Among them there is the Westminster Parliamentary Constituency (WPC) map. There is also the Local Administrative District (LAD) map.

Each LAD maintains the electoral register for its area. Occasionally a small LAD will merge this function with a neighbouring LAD's Electoral Service department and one team will process all the electors for two LADs. Most LADs are self-sufficient.

A single WPC might have electors in just one LAD or in several neighbouring LADs.

A single LAD might have electors for just one WPC or for several WPCs.

The LAD subdivides into Wards (which elect Councillors for local representation). A ward has polling districts (PD). Each PD has a text polling district code (PDC). I think a polling district always has one polling station.

There are three software companies providing systems to these LADs. Google the words electoral registration software UK and you'll find

[[Halarose EROS]]  
[[Xpress Software]]  
[[Idox Elections]]

All three packages have export options. None employ a common export format.

All will export a snapshot of the LAD's electoral register, or a fraction of it (such as the LAD, a WPC, a Ward, a PD).

All will also export monthly updates to any of those fractions, for anything up to 12 months beyond the snapshot.

A monthly update has instructions to Create all new electors, to Amend existing electors, and to Delete an elector, as at a given month. There's a gotcha in that if a forward-dated instruction is given, several monbthly update files may carry the one forward-dated command until it reaches the actioning month but it must only be actioned once.

If you apply all the update files to an out-of-date snapshot then you end up with an identical file to the current snapshot.

I've no idea why monthly updates exist at all, the LAD might just as easily send out a new snapshot each month. The software companies might say you'd not then know which electors on the snapshot are new electors but that's what we in the trade call twaddle.

I have made observations on [[Fields]] in these files, and on [[How to import data]] from them.