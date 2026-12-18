--------------------------------------------------------------------------------
IPD-IMGT/HLA HLA.dat and IDP-KIR User Manual
--------------------------------------------------------------------------------

This document describes the format and conventions used in the IPD-IMGT/HLA and IPD-KIR flat files. These files are included in the ftp directory on the EBI website. The formatting of the flat files and documentation below is based on guidelines provided by the EMBL Nucleotide User Manual.

The IPD-IMGT/HLA and IPD-KIR Databases are composed of sequence entries. Each entry corresponds to a single contiguous sequence as contributed or reported in the literature. In some cases, entries have been assembled from several papers reporting overlapping sequence regions. Conversely a single paper often provides data for several entries.

### Structure of an Entry

The entries in the database are structured so as to be usable by human readers as well as by computer programs. The explanations, descriptions, classifications and other comments are in ordinary English, and the symbols and formatting employed for the base sequences themselves have been chosen for readability. Wherever possible, symbols familiar to molecular biologists have been used. At the same time, the structure is systematic enough to allow computer programs easily to read, identify, and manipulate the various types of data included.

Each entry in the database is composed of lines. Different types of lines, each with its own format, are used to record the various types of data which make up the entry. In general, fixed format items have been kept to a minimum, and a more syntax-oriented structure adopted for the lines. The two exceptions to this are the sequence data lines and the feature table lines, for which a fixed format was felt to offer significant advantages to the user. Users who write programs to process the database should not assume anything about the column placement of items on lines other than these two: all other line types are free-format.

Note that each line begins with a two-character line code, which indicates the type of information contained in the line. The currently used line types, along with their respective line codes, are listed below:

* ID - identification (begins each entry; 1 per entry)
* SV - sequence version (1 per entry)
* AC - accession number (1 per entry)
* DT - date (2 per entry)
* DE - description (>=1 per entry)
* KW - keyword (>=1 per entry)
* OS - organism species (1 per entry)
* OC - organism classification (1 per entry)
* RN - reference number (>=1 per entry)
* RC - reference comment (>=0 per entry)
* RP - reference positions (>=1 per entry)
* RX - reference cross-reference (>=0 per entry)
* RA - reference author(s) (>=1 per entry)
* RT - reference title (>=1 per entry)
* RL - reference location (>=1 per entry)
* DR - database cross-reference (>=1 per entry)
* FH - feature table header (>=1 per entry)
* FT - feature table data (>=0 per entry)
* CC - comments or notes (1 per entry)
* XX - spacer line (many per entry)
* SQ - sequence header (1 per entry)
* bb - (blanks) sequence data (>=1 per entry)
* // - termination line (ends each entry; 1 per entry)

A sample entry is shown below:

```
ID   KIR00001; SV 2; standard; DNA; HUM; 14738 BP.
XX
AC   KIR00001;
XX
SV   KIR00001.2
XX
DT   17-MAY-2002 (Rel. 1.00.0, Created, Version 1)
DT   30-NOV-2018 (Rel. 2.08.0, Last Updated, Version 2)
XX
DE   KIR2DL1*0010101, Human Killer-cell Immunoglobulin-like Receptor
XX
KW   Human Killer-cell Immunoglobulin-like Receptor; KIR2DL1*0010101;
XX
OS   Homo Sapiens (human)
OC   Eukaryota; Metazoa; Chordata; Vertebrata; Mammalia; Eutheria; Primates;
OC   Catarrhini; Hominidae; Homo.
XX
CC   --------------------------------------------------------------------------
CC   IPD-KIR Release Version 2.16.0
CC   --------------------------------------------------------------------------
CC   Copyrighted by the IPD Database, Distributed under the Creative Commons
CC   Attribution-NoDerivs License, see;
CC   http://www.ebi.ac.uk/ipd/kir/licence/ for further details.
CC   --------------------------------------------------------------------------
CC   The sequence below is the official allele sequence as approved by the
CC   KIR Nomenclature Committee.
CC   Any cross references may differ from the sequence shown below.
CC   --------------------------------------------------------------------------
XX
RN   [1]
RP   1-14738
RX   PUBMED; 7716543.
RA   Colonna M, Samaridis J;
RT   "Cloning of immunoglobulin-superfamily members associated with HLA-C and
RT   HLA-B recognition by human natural killer cells.";
RL   Science 268:405-408(1995).
XX
RN   [2]
RP   1-14738
RX   PUBMED; 17493149.
RA   Hou L, Steiner N, Chen M, Belle I, Ng J, Hurley CK;
RT   "KIR2DL1 allelic diversity: four new alleles characterized in a bone
RT   marrow transplant population and three families.";
RL   Tissue Antigens 69:250-254(2007).
XX
RN   [3]
RP   1-14738
RX   PUBMED; 29653034.
RA   Bultitude WP, Gymer AW, Robinson J, Mayor NP, Marsh SGE;
RT   "KIR2DL1 allele sequence extensions and discovery of 2DL1*0010102 and
RT   2DL1*0010103 allele by DNA sequencing.";
RL   HLA 91:546-547(2018).
XX
DR   EMBL; DQ666834; DQ666834.1.
DR   EMBL; L41267; L41267.1.
DR   EMBL; LT984761; LT984761.1.
DR   EMBL; LT984765; LT984765.1.
DR   EMBL; LT984766; LT984766.1.
DR   EMBL; LT984777; LT984777.1.
DR   EMBL; LT984779; LT984779.1.
DR   EMBL; LT984785; LT984785.1.
DR   EMBL; LT984789; LT984789.1.
XX
FH   Key             Location/Qualifiers
FH
FT   source          1..14738
FT                   /organism="Homo sapiens"
FT                   /mol_type="genomic DNA"
FT                   /db_xref="taxon:9606"
FT                   /ethnic="European, Undefined"
FT                   /cell_line="AN_D01556"
FT                   /cell_line="AN_D02432"
FT                   /cell_line="AN_D02492"
FT                   /cell_line="AN_P01919"
FT                   /cell_line="AN_P03143"
FT                   /cell_line="AN_P03977"
FT                   /cell_line="AN_P05797"
FT                   /cell_line="BF1"
FT                   /cell_line="RDP4"
FT   CDS             join(269..302,1267..1302,3751..4050,5580..5873,9027..9077,
FT                   13337..13438,13901..13953,14052..14228)
FT                   /codon_start=1
FT                   /gene="KIR2DL1"
FT                   /allele="KIR2DL1*0010101"
FT                   /product="KIR2DL1 Killer-cell Immunoglobulin-like Receptor"
FT                   /translation="MSLLVVSMACVGFFLLQGAWPHEGVHRKPSLLAHPGPLVKSEETV
FT                   ILQCWSDVMFEHFLLHREGMFNDTLRLIGEHHDGVSKANFSISRMTQDLAGTYRCYGSV
FT                   THSPYQVSAPSDPLDIVIIGLYEKPSLSAQPGPTVLAGENVTLSCSSRSSYDMYHLSRE
FT                   GEAHERRLPAGPKVNGTFQADFPLGPATHGGTYRCFGSFHDSPYEWSKSSDPLLVSVTG
FT                   NPSNSWPSPTEPSSKTGNPRHLHILIGTSVVIILFILLFFLLHRWCSNKKNAAVMDQES
FT                   AGNRTANSEDSDEQDPQEVTYTQLNHCVFTQRKITRPSQRPKTPPTDIIVYTELPNAES
FT                   RSKVVSCP"
FT   UTR             1..268
FT   exon            269..302
FT                   /number="1"
FT   intron          303..1266
FT                   /number="1"
FT   exon            1267..1302
FT                   /number="2"
FT   intron          1303..2029
FT                   /number="2"
FT   exon            2030..2311
FT                   /number="3"
FT                   /pseudo
FT   intron          2312..3750
FT                   /number="3"
FT   exon            3751..4050
FT                   /number="4"
FT   intron          4051..5579
FT                   /number="4"
FT   exon            5580..5873
FT                   /number="5"
FT   intron          5874..9026
FT                   /number="5"
FT   exon            9027..9077
FT                   /number="6"
FT   intron          9078..13336
FT                   /number="6"
FT   exon            13337..13438
FT                   /number="7"
FT   intron          13439..13900
FT                   /number="7"
FT   exon            13901..13953
FT                   /number="8"
FT   intron          13954..14051
FT                   /number="8"
FT   exon            14052..14228
FT                   /number="9"
FT   UTR             14229..14738
SQ   Sequence 14738 BP; 3930 A; 3429 C; 3697 G; 3682 T; 0 other;
     gttcgggagg ttggatctca gacgtgtttt gagttggtca tagtgaagga cactaggtgt        60
     caaattctag cgagaacaat ttccaggaag ccgtgttccg ctcttgagcg agcacccact       120
     gggcctcatg caaggtagaa aaagcctgcg tacgtcaccc tcccatgatg tggtcaacat       180
     gtaaactgca tgggcagggc gccaaataac atcctgtgcg ctgctgagct gagctcggtc       240
     gcggctgcct gtctgctccg gcagcaccat gtcgctcttg gtcgtcagca tggcgtgtgt       300
     tggtgagtcc tggaaagcaa tagagggagg gagtgagggg atggagatct gggcccagag       360
     gtggagatat aggcctggag gtggagttat gggcctggag tggagatctg ggcctggagt       420
     ggatatatgg gcctagagat ggagtgatgg gcctagaagt ggagatctgg gcccagaggt       480
     cgagatatag gcctggaggt ggagtgatgg gactgtagtg gagatctggg cctggagtgg       540
     agataggaac ctggagggga gataggaacc tggaggggag atatgggcct ggaggtggag       600
     atatgggcct ggagtggagt catgggcctg gaggtggagt tacgggcctg cagtagagat       660
     atgggcctga agtggagaca tgggcctgga gtggagatat gggccaggag tggagatatg       720
     ggcctagagg tcgatatctg ggcctggagt ggagatatgg gccaggagtg gagatatggg       780
     cctagaggtc gatatctggg cctggagagg agatatgtgc ctaggatgga gatacgggcc       840
     tgggtgtgga gatatgggac tggagaggat atatgggcct ggagtggaga tatgggactg       900
     gagaggagat atggacctgg agtggagata agggcctgga ttggagatat gggcccaggg       960
     tggagatctg agcctggatt ggagatatgg gcctggattg gcgatatggg cttagggtgg      1020
     aaatatcggc ctggagtgga gatatgggcc tggagtggag atatgggctt gaggtgggga      1080
     tatggacctg gaggctgggt ctctgcacaa ccgacagccc tgttcttggg tgcaggtagg      1140
     cactgagggt gagtttacct tcagcccagg aagggcctgg ctaccaagac tcacagccca      1200
     gtgggggcag caagggtgcc ctggtttgcc tgcagatggg tcatccatca tgatctttct      1260
     ttccagggtt cttcttgctg cagggggcct ggccacatga gggtgagtcc ttctccaaac      1320
     cttcgggtgt catctcccca cataagagga ttttcctgaa atgggaggga agtcctgtca      1380
     gggagtctct cataaactag gaagaaggga ccctggggtg ctgggcccac atttctgacc      1440
     ttgcctccct ggcctttcat tcccttggca gagtcaagtt ctgtggggac cagggttaga      1500
     ctacggtgct caaagctggg gtgtgtggtg gggaagtggt aggaacagca gatcctctga      1560
     ggacaaaggt gttactcaca cacttcagcg tttccatgac ggtaggggct gcagtgtggc      1620
     tgctgtcatt ctaccagaag aggtgggaaa accacagcca tggccctgac attccaatcc      1680
     tctgatgggg actcagttgt ttattttcgt tcaggcatcg gctgatattc cattctcaaa      1740
     ggacatgccc tccaccccat gtctaccctg tgttgtttta tgtgagtaat cttacagtat      1800
     taaaatctag taggagtctc ttactcagca cttgctcaaa gttctcagct gacacttttg      1860
     ttgtagggag acaccttgtg tttgcgggat gggtccttcc tttagccctg ggcaccaagg      1920
     tgtgatagca gccatagaaa cttggaaagc gaggagaatc ttcagagcac agggagggag      1980
     gggcggctcc acatcctcct ctctaaggcg gtgcctcctt ctccccacgg tggtcaggac      2040
     aagcccttgc tgtctgcctg gccaagccct gtggtgcctc caggacatgt gattcttcag      2100
     tgtcattctt atcttgggtt taacaacttc agtctgtaaa aggaagatgg ggtgcctgtc      2160
     cctgagctct acaacataat attctggaac agccttttca tgggccctgt gaccccagca      2220
     cacgcaggga cctatacatg tcggggttca caaccacact accccagtgg gtggtcggca      2280
     cccagcaacc ccctggagat cacggtcaca ggtcagaggg ctcctgtctg ggattctcct      2340
     tgtcccacct cctgaatccc agagctcctg gtgggcgtgt ccttgcgggt cccatcatgc      2400
     aagtcctgac tgtatttggg gtaaaggggg attgaataca gggaaatggg tgctgtggtg      2460
     ggaagaataa ttgtccccag tgatgactac attctaatcc ctggagtctg tgactattta      2520
     tgatataggg gaagggactg aaggagaaga tggaggtcag gttgttgatg agttgacctt      2580
     gagatgggga gacagcctgg actgtcctga tgggctcagt gtagtcacag gggtccacat      2640
     gaaaggagga ggaagagggg agtggggatt acagcagcat aatgggagtc tccatcagct      2700
     ttgaaggtgg aggaagtcca ggagccatga atgcaggtgg cctatagagg ctggaaaagt      2760
     caaggaactg attctcctga gtctccagag ggaacgaagc cctgcaggtg ccttgatttt      2820
     acccacgaca aacagggtcc gatttctgtc tccagaattg gaaggggtta gtgtgctctc      2880
     tcctggtgcc atgcttctga taattttcta cagcagcaac aggaaaccaa cactggaacc      2940
     caggtcaagg acaagttaag aaacaacaca aggatagcca ggcatggtgg caggtgcatg      3000
     taatcctagc gacttgggag gctgagggca ggagaatcac ttgaacccag gagacagagg      3060
     ttgcagtgag cctagaccac accacttcac tccagcctgg gcaaaggagt gagactctgt      3120
     tgccaaaatt aattaattaa ttaaagaaac caaacaagga gaaggttggc tacactgaga      3180
     tcagcaaggc tcagatgatg atgccaccac caggctccat ccacataggg agcggttgat      3240
     actcctccaa ccagcaccag gagccagcct atggaagctg gcactggcat ggcaagagtg      3300
     gctcccagtc cctaccagga acagggtgtg tggccactgg tgcctgcctt actgatcagt      3360
     tcatacctcc tgccaaggat tccaattcgt ccaaaagaga ttgaaccagg ctgctaagag      3420
     cctggatgtg cagcctatcc tggttcctct tccaccccca catagacagc aggaaagaca      3480
     ttagttcgaa atagatacaa cagcccaaga gatgaggctg agcccagcgg caagggaatc      3540
     agaggctact agagacagag ggacagagaa gagtgaggga gacagatgga aggacctgca      3600
     ccaggagtta tgggcacaga aaagaacatg aagacacaga gaggaaggag agagataaga      3660
     caccaggaag gggaagcctg actcaatcca ggtgccatgg atgggatgat aaagagagac      3720
     accttctaaa ctcacaacct ctcttcctag gagtccacag aaaaccttcc ctcctggccc      3780
     acccaggtcc cctggtgaaa tcagaagaga cagtcatcct gcaatgttgg tcagatgtca      3840
     tgtttgaaca cttccttctg cacagagagg ggatgtttaa cgacactttg cgcctcattg      3900
     gagaacacca tgatggggtc tccaaggcca acttctccat cagtcgcatg acgcaagacc      3960
     tggcagggac ctacagatgc tacggttctg ttactcactc cccctatcag gtgtcagctc      4020
     ccagtgaccc tctggacatc gtgatcatag gtgagagtgt ccagactttc ttctcattgt      4080
     cattgggatg cagagtgaat gatccaggaa ttggagaccc aggtggctgt aaggaagatg      4140
     agcttggtat tcttatggag agagactgac ttggtgaggt ctgtgccaac agagacagag      4200
     aaacaggaga cacaagtaga gaccaggtgt cataacagag aacagacaca ggggccatac      4260
     cgggagttag aaaagacaga aagagttaaa ggagacacac agacagacat gtcccagaga      4320
     gaggtgtccc tccatgctga ctttgctcag agacctggca caggttagaa gtttcatttc      4380
     tgttttacct ccacaaagtg ttctctacca ggagaaccca aggacaccca tatttctgac      4440
     ctgagttggg ccctgtggcc tcaggccttg tggcacctac agatgccatg tttattctga      4500
     cacctctgcc ttccatgtaa tggagagtaa tcgtcccagg atatcatggc cccacaacac      4560
     caacccctgt atgctgtgtg aacttgtagt ctccagactg gattctgagg ctcatattcc      4620
     aaataagccc acttatgaga ggatcagtga gaggcacaga gagaaatcag ggacaccaaa      4680
     aagcaaagac ataaacacac agagaatgag ccagaggaag gagattgaga gactcacaga      4740
     cacataaaga gagagaaaag agggcagaga agtgagaatg atggaaggga gcagagaaaa      4800
     gcactaaaat tagactcctg agggagaggc acaaggacat tgaaagatgg agatgtgggg      4860
     atgaattgca gagattccaa agagaactag agagaccgag aggcagagca agacagatga      4920
     tagatggata gatatagata gatgataaat aggtagatga tagataatag gttatagata      4980
     catagatgat gattgattga ttcattaata gatgagacat agagatgatg atgatgaaga      5040
     cagatagata gataatacat agagatacag aggcagacat agagaaatca tagagagaga      5100
     gagatgatac atagatatag ataatagatg attgatggat agatagacaa ttgatggata      5160
     aatagatgat atatagatat agatgacagg tagagaattt gtagataggc accgaataga      5220
     taaatagata gatcgataga taatagatag aaatatgcag aaagttatga acaggacaca      5280
     aagtgagaaa ctcagaatta aaaaaagtaa catcaagtca accaatccaa ggagagtcag      5340
     agagaataaa acaatccaaa aagagaaaac atatctagag gtggggaagt gaggtcagag      5400
     acctagagag acagagaagg tggaaggagg aaatagacat gaagagcgat ggggtagagg      5460
     gtgagagaga gagagagaga gcattaggtc atagaacagg ggagtgagtt ctcagctcag      5520
     gtgaagggag ctgtgacaaa gaagatcctc cctgaggaaa ctgcctcttc tccttccagg      5580
     tctatatgag aaaccttctc tctcagccca gccgggcccc acggttctgg caggagagaa      5640
     tgtgaccttg tcctgcagct cccggagctc ctatgacatg taccatctat ccagggaagg      5700
     ggaggcccat gaacgtaggc tccctgcagg gcccaaggtc aacggaacat tccaggctga      5760
     ctttcctctg ggccctgcca cccacggagg gacctacaga tgcttcggct ctttccatga      5820
     ctctccatac gagtggtcaa agtcaagtga cccactgctt gtttctgtca caggtgagga      5880
     aagcccatgg ctgtcccatg tcctatgatc ctagagcctt agctgaggag cttcctgctg      5940
     aggatggaga gaagcatgga cagatgcaga gagaagacgc agcctcggtg tgagggaggg      6000
     atcagggcac aggatggccg acagggcacc tccaaaccct cctacatggc ctgcatggag      6060
     gcccacggcc agggctccag gcacccaggc agatggagaa agcggtcagg agagacccag      6120
     aggagggaga ctgggctcag tttggggaga tcagaggttc cctcagcccc tcaaccttac      6180
     ccatttccca gaagcccatc ctggcctctc acccacacag agatgtcatc accagcaacc      6240
     cctacaccct ttacttttct ttgaagaaat atttattgag gataaatata cctatatagc      6300
     ttaccacttt taacattttt ttttgaggtg gagtctagct ctgtccccta tgatggagtg      6360
     cagtggcaca atctcagctc actgcaacct ccgcctcctg ggttcaagcg attctcctgc      6420
     ctcagccacc tgagtagcta gtgctacagg cacgcaccac cacgccaggc tactttttgt      6480
     atttttagta gagaggtggt ttcaccatgt tggtcgagct ggtctcgaac tcctgaccac      6540
     gtgatccacc cgcatcagcc tcccaaagtg ctgggattac aggcatgggc caccaggccc      6600
     agccacattt accattttta agtgtaaagt ctagtggtca taaatacatt tttatatata      6660
     tatatatata catttttttt accctccacc cttttcttcc tgtcctccag tagccaccat      6720
     tctactctct accttcatga gatccacctt ttagctcctg tatatgggtg agaaatggga      6780
     atctttttaa tgacctccag ttccatccat gtggctgcaa atgacaggat gttattcttt      6840
     ctatggatga gtagtctcca ctgtgcgtat gtactacatt ctctctatcc attcacccac      6900
     tgatgggcag gtaggttgac tcctcatctt ggctactgtg aacagtgctg caccaatcat      6960
     acgagtgcag atatcacttc gatatgttga tttactttcc tttggatata aacccagtag      7020
     tgaaattgct ggatactatg aaagttctct tttttttttt tttttctttt ttgagaaaga      7080
     gtttccctcc ttagcccaag ctggagtcaa agtggtgcaa cgttggctca ttgcaacctc      7140
     cgcctcctgg gttcaaatga ttttcctgcc tcagcctccc tagtagctgg gattacaggt      7200
     gcacaccacc atgcctggct actttttggt ttttttagta tagatgcggt ttccccatgt      7260
     tggctgggct gctctcaaac tcatgacctc aactgaggtg cccgcctcag tctcccaaag      7320
     tgccgggatt acaggcatga tccacctcac ccaacctctt tttagttctt taaaggactt      7380
     ccatactttt ctccgtaatg gctgtactaa tttacactcc tcccaacagg gtaccagggt      7440
     tctcctttct ctaccacctt gccagcattt cttttgcctg tcttgcagct aaaagccatt      7500
     ttattttatt tcattttatt ttgagatgga gttttgctct tctcacccag gctggagtgc      7560
     agtggcgcta tctcggctca ccacaacctc cacctcccag gttcaagcga ttctcctgcc      7620
     tcagcctccc gagtagctgg aattacaggc acacgccacc acgccctact aatttttgta      7680
     tttttagtag agacagcgtt tctctatgtg ggtcagactg gtctcaaact cccaacctta      7740
     tgagattcac ccacctcagg ttctcaaagt tctaggatga cacaagtgag ccacctcacc      7800
     cggcctaaaa gccattttaa tggggtgaga tgaaaactca ctttgatttt aatttgcgtt      7860
     tctctgatga tgagtgatac tgagcacttt ttcgtatgtg gggaaatttc atgtcttttg      7920
     ctcctttttc aattaaatca tttgttttat tgagttgttt gagcttctta tatttctagt      7980
     tattaatccc atctcagatg catagtttgc acatatttgc tcccaatctg tgggttgtct      8040
     cttcactttg ttggtttatt tttagcagtg ctgaagttgc ttagtttgag gtaatcccaa      8100
     tggtctattt ttgcttcgat tacttgtgtt ttgaaggttt aaaacaaaat gtcttccttc      8160
     agacaaacgt cctggagcat ttccccaata ttttgttcta cgtgtttcat aggttcaggc      8220
     cttagactca catctttaat ccattttcat ttgatttttg tgtatggtga caggtagagt      8280
     tgcagtttca ttcctctgca tgtagatgtc caggtttccc tgcactgttt attgaaaaga      8340
     ctgtcctttc ctgattgtga gttcttggca tctttgtcaa agtccattgg atgggctggg      8400
     cttggtggct aacacctgca atttcagcac tttgggagcc cgaggtgggt ggatcacctg      8460
     aggccaggag ttcaagatta gtctggccaa cgtgatgaaa catcgtctcc actaaaaata      8520
     taaaaattag ctgagcatgg tggtcagcac ctgtaatacc actactcagg aatttgaggc      8580
     aagagaatga ttgaacccag gaggctgagg ttgcagtgaa ccgagattgc acctctgcac      8640
     tccagcctga gtgacagagc aagactccat ctcaaaagaa aaaataaaaa accattggat      8700
     gtaaatgcat ggaatatatc tgtgttattc attctgctcc gttgttctat gtgcctttct      8760
     ttatgccaat gtcatgctat tttgcttact acagctctgt aacatatttt gagatcaggt      8820
     agtgtgatgc tcctgttttc tctttatatc ttgaagtctc aagacagtgg gtgtcatata      8880
     aaaaaattat ggaaaaaagg atcccaggac tcccagggcc caatattaga taagagagtg      8940
     ttggccatga accatcctca aagatttcca ctgagtggag gacagacacc ctcatttcct      9000
     cacctctctc ctgtctcatg ttctaggaaa cccttcaaat agttggcctt cacccactga      9060
     accaagctcc aaaaccggtg agtacagaac cctcttatat ccgcttttgg aaccctgggg      9120
     aggtgggaac cttggattca ggcgttgact cagcatctca cagctctgac attgtacact      9180
     tgtcttccac catctccgaa ctccagatac tcctacagcg aaagggatct gggcccaaca      9240
     cagggctcag tgaaatctct tcatctctca ttttatggag ctgagacctc ctacaagcta      9300
     gaagaatgat tgccaatctg acatccttct caggaaaaat gcaatgtttg ttctacctgc      9360
     attcctaact ggaggataaa ttcctggaga cttgagagag ggaagggaag ggaacatctg      9420
     atgagggcaa ggtgttttag agaagttcca cttgccaagg aatgagctcc tgtaggtcat      9480
     gaagcaaccc tggctgactc cgcagagaaa gagccttgcc gtaacagaga acagagctca      9540
     tgcacgcaca cttcgactca ctgactcatt cagccacggc cccatgctca ggctgtgcag      9600
     tgtggaacct tttcctattg ttgccataac aaatttccac aagattcgtg ggtgaaaaca      9660
     aaacggtttt ttaattatct tacagtgctg tagctcaaag taggaagtgc atcttactgg      9720
     gctaaaatca aggtgacagc aaggctgcct tccctctgag gattccaggc acgaatctgc      9780
     ttctcacttg tcccagcttc taaaggctcc cagttccttg gctcctggtc cccttcctcc      9840
     ttcctcaaag cccacaaaga ctggtcacat ctcacatggc atcactcagt gccttcttcc      9900
     ttaccacacc tctttctctg agtgctgctc tcccttcttc ctcatctttt gaaaacttgg      9960
     ggattctatt gggttcacca agatgaaaat ccctcataat ctcctggaaa tcatccagga     10020
     tacccttgtt ttaagttcag ctgattagca accataattc catctgcaat cttcattcct     10080
     cctttccatg taaaataaca tattcacaag ctgtggaggc taggacaggg acattttggg     10140
     gtgggacagc attctcctgc cttccacaaa cagtgaacaa gatgcatttg gcctctgccc     10200
     ttgggacact gatattgcag atggttaaat gggagggcag aaaatgaacg cacaagtgga     10260
     tctataaatg aatggtccat tgggaagcat ctgtgcatga aatctatttt ttgtttgttc     10320
     ttttgtttat tgagacagag tcgccctctg tcttccaggc tacagtgcag tgtcacgatc     10380
     ttggctcact gcaacctgcg tctcctggat tcaagtgatt ctcctgcctc cgcctctcga     10440
     gtagctggga ttacaggcaa ctgccaccgt gcccggctaa ttctttttgt atattttttg     10500
     tagagaggat gtttcaccac gttggccaag cttgtctgaa actcccaacc tcaagtgatc     10560
     cgaccgtctc agcatgccaa agtaatggga ctacaggcgt gagccactgt gcccagccag     10620
     aattcaaaat caataataga taatgctgag tgtatgattt caggtgacaa agaaggtctc     10680
     actattcaga tatttgtgac attaatgaaa aacacggaat gaacccctga aagattggcg     10740
     gaaggatttt gcacacacag ctgtcagcca tgaaggcaca aaggtgaaaa caatctgatg     10800
     tggaaggaag aggctctgcc tcaaatgctg ggaatgaggt ggggagaatg acaagacgac     10860
     tgtagagaga cggagagcac actgggtaca caggaaacta aggaggaaca aggagtgtgt     10920
     gtttgacact cacagccatt ggattcacct cggggtaacc aggaatccct acatgattaa     10980
     tatgactgac atgaaaataa gggaggccca ggtgcataac tggaatctag gagaccgtgg     11040
     aaaaggcaat tgccgcccca ctggtgaaat gtggtgctga tttagacact aaatgaatga     11100
     agtagatgga tataagatat gtttgtgagg tagaatcatt gactggaaag gcttactggg     11160
     tttgattttc ctacttgttt aatcctcgct taattaattt ctttctgaga tttattcatc     11220
     ctacacataa atcaatacct ggcaaaggag tgacagatat atgagtggtg gtggaaatga     11280
     agagacttat tatagcataa tatacaagtc tgtgaacagt ggctcacgcc tgtaacctag     11340
     cactgcagga ggccaaggtg ggtggattcc atgaagtcag gagttccaga ccagcctggc     11400
     caacgtggtg aaaccctatc tctactaaaa atacaaaaat tagccgagca cgatggtgca     11460
     tccctgtaat cccagctcct attctggagg atgaagcagg agaatgactt caacccagta     11520
     ggtggaggtt gcagtgagtg gagattgcat cactgcactc cagcctgggg gacacaagga     11580
     gactctatct caaaaaataa aaataagaaa tacataaata taataaaaca cacacgaatg     11640
     acaaaggcac ctgaattcca atcatgattt ttctatttct ctataattac ttctttgatc     11700
     ctttatctta tccattaggc aatgagccta aaacctcttc cctatttggc tttctgtgag     11760
     catgagatca tatagaaaat gtgaaagccc gctgaatcct ccagcacaga tcctggaata     11820
     gagaaagtgc tctggtcatc acaaaaaaaa cttgcccact cacccaaatc ccccacctca     11880
     cccctacttc caatcacctg tggagattca gatagaccat ggggaggtaa acattaacac     11940
     tccttggagt gagtccagat cttggaatca gagatcagtg ccagcactag ctcctgctcc     12000
     cctttcctac taattcacag gaggacaggt ggttttgaag caatagatgg ccgagggggt     12060
     ggtccttccc ccagcctctc gggtagaaca gcagcctaat atgtgtctcc cgagatcaca     12120
     aagagcagca ggtttcacac gggcttcaac actatttcct ggccgtttga cataagagaa     12180
     ttctatttcg ctttttttat cttgatttca cttttatttt ctttccttgg agaatgcaag     12240
     ttgtttgatt caagaatgct gtggatgtag aaaccctaaa gcacattcgc tgtgaatcaa     12300
     tcccagtcca gtcttcccag agaagactct aaacacctcc tggactgcac ctgggcctat     12360
     gccaattcct atcactcacc gtcactccag ggagacagaa cacacagaga atacgttaca     12420
     taggcaggtt cattactaac agataagcag cgagtgacaa cagaaaccta tatttcaatg     12480
     tgacccagtc cctcaaggct cagaaaagct cctcgggaca tatggagtca ccccatttgc     12540
     agtgtagctg cgggaagcca gaaagcagcc cagcctgggt tttgtaccct ggagccacag     12600
     gaagcactca gctaaagcac tgcatgaggt cctccaggaa gaacaggaag acagcccagg     12660
     gtgttctgag acgttcctcc tgatctcagg aagttgctgt cttaggccat ttttgttgct     12720
     ctaaaggaac acttgagcct cggtaacttc taaagaaaag agattggttt gcctcaccgt     12780
     tctgcaggct gtactggaag catggcacca gcatctattt ctcgtgacgg cctcaggctg     12840
     ctcccactct ggcagaaggg aaggagggtc tgtctgtgca gagaccacag agatcacacg     12900
     gcaagagagg gagcaagggg gagggggagt gatggagctt ccaagctctt tttaacaacc     12960
     agctctccgg gaactaatag agggggaact tgctaacccc gtctccttgg gacagcattg     13020
     atgtgttcat gatggatcca cctccatgac ccaaacacct ctcaagaggc ccaacctccc     13080
     acagtggggg tgaaatttca atgtgaggtt tgaaggggtc aaacatctca actaaagtag     13140
     tcgtatcctc agcacgttct atggttacta tgagagctat aactgaaaaa gcaggagaaa     13200
     gctgggtctc ctgccatctg ggtgcttgtc ctaaagaggt gttttatgtg gttacctgtc     13260
     aatcaagaaa tgcgagacaa ttcataaaga ggaactgcta agattagctt cttattggtg     13320
     tctcatcttc ttccaggtaa cccccgacac ctgcacattc tgattgggac ctcagtggtc     13380
     atcatcctct tcatcctcct cttctttctc cttcatcgct ggtgctccaa caaaaaaagt     13440
     aagtctcatg aagcagaggc cagagagctc agggccatgt ggggaagcag gatgggagca     13500
     ctcaggtgtg tgttcctcac aaacaggatg gtccctggcc caaggcagca gccacagagg     13560
     caggactttc tagagagggc accagactcc ctgtccctgc cttcaactca cagaccgttg     13620
     cctgattctg aactgtatcc tcatgtcccc tgcagccact cacatccagg agaaggttcc     13680
     atgacaggca gaaagtggga gacagaatca atgggatggg aactcagagc tattcatggg     13740
     atgggtcctt gagctcagag agatagaatg tctgagtctg ctgttggcaa ctgagggacc     13800
     tcagccacct atggtctccc cctgtatgtt ggtatctgct tatgaaatga ggacccagaa     13860
     gtgccctccg agctgttttg ttgacttccg tcttctacag atgctgcggt aatggaccaa     13920
     gagtctgcag gaaacagaac agcgaatagc gaggtaggta ctcctcggcc cgggctcgtg     13980
     gctactgtta ttcccaaaga gtcctggaaa atgtgagcac cctccctcac tcagcatttc     14040
     cctctctcca ggactctgat gaacaagacc ctcaggaggt gacatacaca cagttgaatc     14100
     actgcgtttt cacacagaga aaaatcactc gcccttctca gaggcccaag acacccccaa     14160
     cagatatcat cgtgtacacg gaacttccaa atgctgagtc cagatccaaa gttgtctcct     14220
     gcccatgagc accacagtca ggccttgagg gcgtcttcta gggagacaac agccctgtct     14280
     caaaaccggg ttgccagctc ccatgtacca gcagctggaa tctgaaggca tgagtctgca     14340
     tcttagggca tcgatcttcc tcacaccaca aatctgaatg tgcctctcac ttgcttacaa     14400
     atgtctaagg tccccactgc ctgctggaga aaaaacacac tcctttgctt agcccacaat     14460
     tctccatttc acttgacccc tgcccacctc tccaacctaa ctggcttact tcctagtcta     14520
     cttgaggctg caatcacact gaggaactca caattccaaa catacaagag gctccctctt     14580
     aacgcagcac ttagacacgt gttgttccac cttccctcat gctgttccac ctcccctcag     14640
     actagctttc agtcttctgt cagcagtaaa acttatatat tttttaaaat aacttcaatg     14700
     tagttttcca tccttcaaat aaacatgtct gcccccat                             14738
//
```

### The ID Line

The ID (IDentification) line is always the first line of an entry. The general form of the ID line is:

`ID   entryname  dataclass; molecule; division; sequence length BP`

Entryname: The entry name is a unique identifier generated by the IPD-KIR Database. This is used to identify each allele and to provide an accession number. EMBL accession numbers are not used, as although the sequence is derived from an EMBL entry the data is not the same and so new identifiers have been provided for the IPD-KIR . The identifier follows the form 'KIR' then a five digit code.

Sequence Version Number: The sequence version included in this file.

Dataclass: The class of each entry is indicated on the first (ID) line of the entry. Entries distributed and made publicly available are of dataclass 'standard'.

Molecule Type: All entries are of the molecular type "DNA".

Database division: This indicates to which division the entry belongs. All entries are of the division "HUM".

Sequence length: The last item on the ID line is the length of the sequence (the total number of bases in the sequence). This number includes base positions reported as present but undetermined (coded as "N").

An example of a complete identification line is shown below:

`ID   KIR00001; SV 2; standard; DNA; HUM; 14738 BP.`

### The AC Line

The AC (ACcession number) line lists the accession number associated with the entry. An example of an accession number line is shown below:

`AC   KIR00001;`

Each accession number is terminated by a semicolon. Accession numbers are the primary means of identifying sequences providing a stable way of identifying entries from release to release. Accession numbers allow unambiguous citation of database entries.

An accession number is dropped from the database only when the data to which it was assigned have been completely removed from the database.

### The SV Line

The SV (Sequence Version number) line lists the version of the nucleotide sequence associated with the entry. An example of an SV line is shown below:

`SV   KIR00001.2`

### The DT Line

The DT lines list when the allele was first assigned an official name. This corresponds to a date in the previous HLA DB. The DT lines also record the latest updates to an allele. There are two kinds of update, sequence and annotation. The DT line records when each of these was last updated and is displayed as follows:

```
DT   DD-MON-YYYY (Rel. #, Created, Version #)
DT   DD-MON-YYYY (Rel. #, Last Updated, Version #)
```

### The DE Line

The DE (Description) lines contain general descriptive information about the sequence stored. This may include the designations of genes for which the sequence codes, the region of the genome from which it is derived, or other information which helps to identify the sequence. This is derived from the EMBL description line, but a standard format is used for all entries. The format for a DE line is:

`DE   description`

### The KW Line

The KW (KeyWord) lines provide information which can be used to generate cross-reference indexes of the sequence entries based on functional, structural, or other categories deemed important. The keywords chosen for each entry serve as a subject reference for the sequence. The IPD-KIR keywords include;

Human Killer-cell Immunoglobulin-like Receptor
The format for a kW line is:

```KW   keyword[; keyword ...].
```

### The OS and OC Lines

The OS and OC lines are set for all entries. The database currently contains only human sequences and so these lines are preset. The format of the OS and OC line is:

```OS   Homo Sapiens (human)
OC   Eukaryota; Metazoa; Chordata; Vertebrata; Mammalia; Eutheria; Primates;
OC   Catarrhini; Hominidae; Homo.
```
     
### The Reference Lines (RN, RP, RX, RA, RT, RL)

The references cited for an entry should be considered a pointer to the literature and not as assigning scientific credit for the elucidation of the sequence. These lines comprise the literature citations within the database. The citations provide access to the papers from which the data has been abstracted. The reference lines for a given citation occur in a block, and are always in the order RN, RP, RX, RA, RT, RL. Example of reference :

```RN   [1]
RP   1-1098
RX   PUBMED; 3375250.
RA   Parham P, Lomen CE, Lawlor DA, Ways JP, Holmes N, Coppin HL, Salter RD,
RA   Wan AM, Ennis PD;
RT   "Nature of polymorphism in HLA-A, -B, and -C molecules";
RL   PNAS USA 85:4005-4009(1988).
```

The RN (Reference Number) line gives a unique number to each reference Citation within an entry. The reference number is always enclosed in square brackets.

The RP (Reference Position) indicates which part(s) of the sequence are covered by the reference. Note that the numbering scheme is for the sequence as presented in the database entry (i.e. from 5' to 3' starting at 1), not the scheme used by the authors in the reference should it differ.

The RX (reference cross-reference) line type is a optional line type which contains a cross-reference to an external citation or abstract database. For example, if a journal citation exists in the PUBMED database, there will be an RX line pointing at the relevant PUBMED identifier.

The RA (Reference Author) lines list the authors of the paper (or other work) cited. All of the authors are included, and are listed in the order given in the paper. The names are listed surname first followed by a blank followed by initial(s) with periods. The author names are separated by commas and terminated by a semicolon. As many RA lines as necessary are included for each reference.

The RT (Reference Title) lines give the title of the paper (or other work) as exactly as is possible given the limitations of computer character sets. Note that the form used is that which would be used in a citation rather than that displayed at the top of the published paper. The title is enclosed in double quotes, and may be continued over several lines as necessary. The title lines are terminated by a semicolon.

The RL (Reference Location) line contains the conventional citation information for the reference. In general, the RL lines alone are sufficient to find the paper in question. They include the journal, volume number, page range and year for each paper. Journal names are abbreviated according to existing ISO standards (International Standard Serial Number). The format for the location lines is:

`RL   journal vol:pp-pp(year).`

### The DR Line

The DR (Database Cross-reference) line cross-references other databases which contain information related to the entry in which the DR line appears. For example, if the protein translation of a sequence exists in the UniProtKB/Swiss-prot database there will be a DR line pointing to the relevant UniProtKB/Swiss-prot entry. The format of the DR line is as follows:

`DR  database_identifier; primary_identifier; secondary_identifier.`

The first item on the DR line, the database identifier, is the abbreviated name of the data collection to which reference is made. The second item on the DR line, the primary identifier, is a pointer to the entry in the external database to which reference is being made. The third item on the DR line is the secondary identifier, if available, from the referenced database.
Feature Table Definitions

The feature table contains information about genes and gene products, as well as regions of biological significance reported in a sequence. It contains information on regions of the sequence that code for proteins and RNA molecules. The IPD-IMGT/HLA format is based on the EMBL flat file format. Currently the database provides only feature keys and qualifiers already used by the EMBL system.

### The FH Line

The first two lines of the feature table in the IPD-IMGT/HLA entries are feature header (FH) lines, specific to the EMBL flat file format. The FH (Feature Header) lines are present only to improve readability of an entry when it is printed or displayed on a terminal screen. The lines contain no data and may be ignored by computer programs. The format of these lines is always the same:

```
FH   Key             Location/Qualifiers
FH
```

The first line provides column headings for the feature table, and the second line serves as a spacer. If an entry contains no feature table (i.e. no FT lines - see below), the FH lines will not appear.

### The FT Line

The FT (Feature Table) lines provide a mechanism for the annotation of the sequence data. Regions or sites in the sequence which are of interest are listed in the table. In general, the features in the feature table represent signals or other characteristics reported in the cited references. In some cases, ambiguities or features noted in the course of data preparation have been included. The feature table is subject to expansion or change as more becomes known about a given sequence.

Features appear on FT lines. The line type code FT appears in columns 1-2 and columns 3-5 are blank. The feature key begins in column 6 and may be no more than 15 characters in length. The location begins in column 26. Feature qualifiers begin on subsequent FT lines at column 26. Location, qualifier, and continuation lines may extend from column 26 to 80. Each qualifier is added on a new line.

The first item on an FT line is the feature key. It starts in column 6 and can continue to column 24. The features provided in the first release of IPD-IMGT/HLA flat files contain only a small amount of information. Further feature keys will be added as annotation of entries progresses. Currently the feature keys listed are the source, CDS and exon information.

The second item on the FT line designates the location of the feature in the sequence. The location begins at column 26. Several conventions are used to indicate sequence location. Base numbers in locations refer to the numbering in the entry, which may differ from the official alignment sequences. The first base in the presented sequence is numbered base 1. Sequences are presented in the 5' to 3' direction. Locations can be described by either a single base or a contiguous span of bases. This is indicated by separating the start and end position by two periods (e.g., 23..79).

Feature qualifiers provide additional information about the individual feature key. The qualifiers take the form of a slash (/) followed by a name and, if applicable, an equal sign (=) and the qualifier value.

The qualifiers can convey many types of information. Text qualifier values are enclosed in double quotation marks. Citation or reference numbers for an entry are enclosed in square brackets ([]) to distinguish them from other numbers. A literal sequence of bases (e.g., "atgcatt") is enclosed in quotation marks. Literal sequences are distinguished from free text by context. Qualifiers that take free text as their values do not take literal sequences, and vice versa. The '/label=' qualifier takes a feature label as its qualifier. Although feature labels are optional, they allow unambiguous references to features. The feature label identifies a feature within an entry; when combined with the accession number and the name of the data bank from which it came, it is a unique tag for that feature.

The first release of the IPD-IMGT/HLA Database used only those qualifiers found in the EMBL feature qualifier definitions. These qualifiers are still used until additional specific qualifiers for the IPD-IMGT/HLA Database are implemented. The first release of the IPD-IMGT/HLA Database using the following feature qualifiers;

* organism - The scientific name of the organism that provided the sequenced genetic material, in all cases this is listed as Homo sapiens (human)
* cell_line - Cell line from which the sequence was obtained. The primary name given to the cell in accompanying HLA cell database.
* ethnic - Possible ethnic origin of the cells sequenced for this allele. This qualifier is devised from only the sequenced cells available.
* codon_start	Indicates the offset at which the first complete codon of a coding feature can be found, relative to the first base of that feature
* product - A general description of the gene product.
* partial - Differentiates between complete and partial region.
* pseudo - Used to mark up sequence that maps to an exon but is not expressed in the CDS
* translation - Translation provides a protein translation of the nucleotide sequence.
* number - A number to indicate the order of genetic elements (e.g., exons or introns) in the 5' to 3' direction.
* note - General qualifier for text descriptions, contains any comments or additional information

### The SQ Line

The nucleotide sequence data is generally present in the database as they have been submitted or published, subject to some conventions which have been adopted for the database as a whole. The sequences are always listed in the direction 5' to 3', regardless of the published order. Bases are numbered sequentially beginning with 1 at the 5' end of the sequence. Where possible a genomic sequence is provided, constructed from a number of different source sequence entries. The SQ (SeQuence header) line marks the beginning of the sequence data and gives a summary of its content. The sequence data line has a line code consisting of two blanks. The sequence is written 60 bases per line, in groups of 10 bases separated by a blank character, beginning at position 6 of the line. Columns 73-80 of each sequence line contain base numbers for easier reading and quick location of regions of interest. The numbers are right justified and indicate the number of the last base on each line. An example is:

```SQ   Sequence 1859 BP; 609 A; 314 C; 355 G; 581 T; 0 other;```

As shown, the line contains the length of the sequence in base pairs followed by its base composition. Bases other than A, C, G and T are grouped together as "other". An example of a data line is:

```     aaacaaacca aatatggatt ttattgtagc catatttgct ctgtttgtta ttagctcatt        60```

### The XX Line

The XX (spacer) line contains no data or comments. Its purpose is to make an entry easier to read on a page or terminal screen by setting off the various types of information in appropriate groupings. XX is used instead of blank lines to avoid confusion with the sequence data lines. The XX lines can always be ignored by computer programs.

### The CC Line

CC lines are free text comments about the entry, and may be used to convey any sort of information thought to be useful.

### The // Line

The // (terminator) line also contains no data or comments. It designates the end of an entry.

### Further Information

For more information about the database, queries (including website) or to subscribe to the IPD mailing lists please contact IPD Support. Please see our licence for our terms of use.
