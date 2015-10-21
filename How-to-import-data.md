The common format for an elector only exists if you make it up yourself, it isn't out there waiting to be picked up.

You need to decide whether to allow uppercase names or addresses. If you don't, you need to translate case.

All the snapshot and update files come with Microsoft end-of-line termination.

Your main problem is that you need your common format to allow selection of electors by constituency, and the constituency information doesn't exist in Xpress or EROS files. So, [pre-process the export](https://github.com/s8r/tcp/blob/master/epds.sh) to build a table of PDCs - fortunately all the export snapshots have the PDC in column 1 - and add the constituency to each by hand. You might ask the LAD for a list of PDs by constituencies but you still need to transfer it to a standard format for the next step. You might have to find the constituency information on the LAD's website, good luck with that.

For each snapshot, use a format-specific import script. Do the same for each monthly update. Merge the output and hey presto, a common-format elector table for all constituencies.