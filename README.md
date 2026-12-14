## About ##

This is a small, special purpose, Java utility for for converting the issue metadata and markdown table in the tdwd/bdq TG2 issues (https://github.com/tdwg/bdq/labels/TG2) into csv for eaiser human consumption.  Issue metadata and the key/value pairs in the markdown table in the body of each issue are placed in columns in an output.csv file in a form suitable for conversion to fittness for use framework rdf and annotated stub java methods by the test-util.sh utility in kurator-ffdq.

**Note: As of 2025-04-01 The TDWG BDQ Standard CORE tests are no longer maintained from the markdown tables in github issues; this code documents how a csv representation of those tests was produced from them.  Supplementary tests are still defined by markdown tables in github issues and use this code**

**Note: As of 2026-11-13, during the public review, the source of truth for the BDQ Standard tests (and the other BDQ vocabularies) is [tdwg/rs.tdwg.org](https://github.com/tdwg/rs.tdwg.org), branch `bdq-source` (`process/bdq-revisions/`), served at [bdq-public-review.rs.tdwg.org](https://bdq-public-review.rs.tdwg.org/); `tg2/_review/vocabulary/bdqtest_term_versions.csv` in tdwg/bdq is a copy that its build still reads (see [tdwg/bdq#340](https://github.com/tdwg/bdq/issues/340)). Test version IRIs have rs.tdwg.org's canonical form `https://rs.tdwg.org/bdqtest/terms/version/<uuid>-<date>`; implementations of tests in the standard cite the version on the test's `DateLastUpdated` in `@ProvidesVersion`. Tests not in the standard (e.g. Supplementary) have no rs.tdwg.org IRI: their `@ProvidesVersion` is `urn:uuid:<uuid>`, with the version date in the javadoc.**

**Note: As of 2026-11-14, the MultiRecord Measures in `multirecord_measures.csv` take their own `SpecificationGuid` and `MethodGuid` from the GUID mapping file (`-g`, `tg2/core/TG2_tests_additional_guids.csv`), keyed by the Measure's GUID, instead of copying those of the Validation they aggregate (empty if the Measure is not in that file). The mapping file's former `Policy` column is no longer read (Policies are in `tg2/core/TG2_policy_guids.csv`), and `tg2/core/usecase_test_list.csv` is now `usecase_test_list_deprecated.csv`: Use Cases come from the list of Tests.**

**Note: As of 2025-04-29, "BDQ" references the BDQ (draft) Standard, "CORE" references the tag for tests included in the initial draft standard, and "bdqtest:" (not bdqcore:) is the namespace abbreviation for the vocabulary containing the test definitions.

**Note: As of 2026-12-14, the Markdown tables in the issues of the BDQ SingleRecord Tests can be kept up to date from the source of truth (rs.tdwg.org `bdq-source`, read from the assembled `bdqtest/bdqtest.csv` on its `bdq` branch) by the backport scripts in tdwg/bdq, [tg2/_build_review/tools/backport/](https://github.com/tdwg/bdq/tree/master/tg2/_build_review/tools/backport): this utility goes from the issue tables to csv, and the backport scripts go from the csv of the current Tests back to the issue tables. The two are meant to round trip: the backport scripts write each list (Information Elements, Parameter(s), Source Authority, Examples) one value per row, the first on the field's row and the rest on rows with an empty TestField, which this utility joins back with commas; and they escape a `|` in a value as `\|`, which this utility keeps (from commit `7104089`). So the values this utility reads from an updated table are those of the source (the backport's `check_tables.py` checks this by parsing the tables the same way). The csv this utility writes has its own column names and adds columns from the mapping files (e.g. GUIDs, Use Cases), so the round trip is of the values in the tables, not of whole files.**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.14057551.svg)](https://doi.org/10.5281/zenodo.14057551)


## Building ##

Build with

    mvn package

## Use ##

Obtain issues tagged as supplementary as json from github API:

    wget "https://api.github.com/repos/tdwg/bdq/issues?labels=Supplementary&per_page=100&state=all" -O supplementalissuelist.json

Prior to 2025-04-01 (with label=CORE https://github.com/tdwg/bdq/issues?q=is%3Aissue+label%3ACORE on web UI) as json from github API:

    #wget "https://api.github.com/repos/tdwg/bdq/issues?labels=CORE&per_page=100"  -O issuelist1.json
    #wget "https://api.github.com/repos/tdwg/bdq/issues?labels=CORE&per_page=100&page=2" -O issuelist2.json

If more than one json file, combine, e.g (using the jq command line JSON processor). 

    jq -s 'flatten | group_by(.id) | map(reduce .[] as $x ({}; . * $x))' issuelist1.json issuelist2.json > issuelist.json

Then convert to csv with issueconverter jar (produces a converted csv file in output.csv)

usage: java -jar issueconverter-1.3.1-SNAPSHOT-jar-with-dependencies.jar
 -f <arg>   JSON file to convert

    java -jar issueconverter-1.3.1-SNAPSHOT-jar-with-dependencies.jar -f supplementalissuelist.json 

The output.csv (produced from issuelist.json) is the file which is checked in to tdwg/bdq as https://github.com/tdwg/bdq/blob/master/tg2/supplementary/TG2_supplementary_tests.csv.

The output.csv (produced from issuelist.json from the CORE tests) was the file which is checked in to tdwg/bdq as https://github.com/tdwg/bdq/blob/master/tg2/core/TG2_tests.csv, which is now the master source for the tests and should not be overwritten by this utility.

Java class anotations are shown on the console as issueconverter is running, if desired, you can capture these
java annotations for each test to a file:

    java -jar issueconverter-1.3.1-SNAPSHOT-jar-with-dependencies.jar -f issuelist.json  > annotations.java

The resulting output.csv should be in suitable form for input into kurator-ffdq utility test-util.sh to generate RDF, for example: 

    sh test-util.sh -config testsuite/testsuite.properties -format JSON-LD \
        -out testsuite/tg2_issues_2018Sept7.json \
        -in testsuite/tg2_issues_2018Sept7.csv

or, in more detail, using the csv copy of the tests in tdwg/bdq to generate the RDF/XML copy of the tests in tdwg/bdq (note, 
other than the test GUIDs, the uuid values in the generated RDF are not stable and will be replaced with each run of 
the test-util.sh utility in kurator-ffdq).  **Lines no longer in use are commented out with #**:  

    cd ~/git
    git clone git@github.com:kurator-org/bdq_issue_to_csv.git
    cd bdq_issue_to_csv
    mvn package
    # wget "https://api.github.com/repos/tdwg/bdq/issues?labels=CORE&per_page=100"  -O issuelist1.json
    # wget "https://api.github.com/repos/tdwg/bdq/issues?labels=CORE&per_page=100&page=2" -O issuelist2.json
    # jq -s 'flatten | group_by(.id) | map(reduce .[] as $x ({}; . * $x))' issuelist1.json issuelist2.json > issuelist.json
    # java -jar ./target/issueconverter-1.3.1-SNAPSHOT-jar-with-dependencies.jar -f issuelist.json -u ../bdq/tg2/core/usecase_test_list.csv -l ../bdq/tg2/core/test_label_mappings.csv -g ../bdq/tg2/core/TG2_tests_additional_guids.csv -a TG2_tests_argument_guids.csv
    cd ~/git
    git clone git@github.com:tdwg/bdq.git
    # cp bdq_issue_to_csv/output.csv bdq/tg2/core/TG2_tests.csv
    # cp bdq_issue_to_csv/multirecord_measures.csv bdq/tg2/core/TG2_multirecord_measure_tests.csv
    git clone git@github.com:kurator-org/kurator-ffdq
    cd kurator-ffdq
    mvn package
    grep -v "AllAmendmentTestsRunOnSingleRecord" ../bdq/tg2/core/TG2_tests.csv  | grep -v "AllDarwin" > data/TG2_tests.csv
    cp ../bdq/tg2/core/TG2_multirecord_measure_tests.csv data/TG2_multirecord_measure_tests.csv
    ./test-util.sh -config data/tg2_tests.properties -format RDFXML -out ../bdq/tg2/core/TG2_tests.xml -in  data/TG2_tests.csv -guidFile ../bdq/tg2/core/TG2_tests_additional_guids.csv -useCaseFile ../bdq/tg2/core/usecase_test_list.csv -ieGuidFile ../bdq/tg2/core/information_element_guids.csv
    ./test-util.sh -config data/tg2_tests.properties -format RDFXML -out ../bdq/tg2/core/TG2_multirecord_measure_tests.xml -in  data/TG2_multirecord_measure_tests.csv -guidFile ../bdq/tg2/core/TG2_tests_additional_guids.csv -useCaseFile ../bdq/tg2/core/usecase_test_list.csv -ieGuidFile ../bdq/tg2/core/information_element_guids.csv

And for supplementary tests: 

    cd ../bdq_issue_to_csv
    wget "https://api.github.com/repos/tdwg/bdq/issues?labels=Supplementary&per_page=100&state=all" -O supplementalissuelist.json
    java -jar target/issueconverter-1.3.1-SNAPSHOT-jar-with-dependencies.jar -f supplementalissuelist.json
    cp ./output.csv ../bdq/tg2/supplementary/TG2_supplementary_tests.csv
    cd ../kurator-ffdq
    grep -v "AllDarwin" ../bdq/tg2/supplementary/TG2_supplementary_tests.csv  > data/TG2_supplementary_tests.csv
    ./test-util.sh -config data/tg2_tests.properties -format RDFXML -out ../bdq/tg2/supplementary/TG2_supplementary_tests.xml -in data/TG2_supplementary_tests.csv -ieGuidFile ../bdq/tg2/core/information_element_guids.csv -guidFile ../bdq/tg2/supplementary/TG2_supplementary_additional_guids.csv

Note, values that do not fit the expections of the controlled vocabularies used in kurator-ffdq may cause rows to be skipped or may cause fatal exceptions in generating the RDF (AllDarwinCoreTerms as a composite information element isn't supported yet, so grep is used to exclude lines in the csv containing that value".

## Related BDQ libraries and applications

This application is one of a set of libraries and applications for the draft TDWG [BDQ Standard](https://bdq.tdwg.org/) (Biodiversity Data Quality), about to go into public review ([review draft](https://bdq.tdwg.org/draft/)). None of them are part of the standard.

| Repository | Kind | Role | Available from |
|---|---|---|---|
| [ffdq-api](https://github.com/kurator-org/ffdq-api) | Library | Java annotations and result API for Test implementations | [Maven Central](https://central.sonatype.com/artifact/org.datakurator/ffdq-api), [latest release](https://github.com/kurator-org/ffdq-api/releases/latest) |
| [kurator-ffdq](https://github.com/kurator-org/kurator-ffdq) | Library | bdqffdq model, RDF reports, Test RDF generation and Test runner | [Maven Central](https://central.sonatype.com/artifact/org.datakurator/kurator-ffdq), [latest release](https://github.com/kurator-org/kurator-ffdq/releases/latest) |
| [sci_name_qc](https://github.com/FilteredPush/sci_name_qc) | Test implementations | NAME Tests | [Maven Central](https://central.sonatype.com/artifact/org.filteredpush/sci_name_qc), [latest release](https://github.com/FilteredPush/sci_name_qc/releases/latest) |
| [event_date_qc](https://github.com/FilteredPush/event_date_qc) | Test implementations | TIME Tests | [Maven Central](https://central.sonatype.com/artifact/org.filteredpush/event_date_qc), [latest release](https://github.com/FilteredPush/event_date_qc/releases/latest) |
| [rec_occur_qc](https://github.com/FilteredPush/rec_occur_qc) | Test implementations | OTHER (metadata) Tests and SingleRecord Measures | [Maven Central](https://central.sonatype.com/artifact/org.filteredpush/rec_occur_qc), [latest release](https://github.com/FilteredPush/rec_occur_qc/releases/latest) |
| [geo_ref_qc](https://github.com/FilteredPush/geo_ref_qc) | Test implementations | SPACE Tests | [Maven Central](https://central.sonatype.com/artifact/org.filteredpush/geo_ref_qc), [latest release](https://github.com/FilteredPush/geo_ref_qc/releases/latest) |
| [bdqtestrunner](https://github.com/FilteredPush/bdqtestrunner) | Application | Checks Test implementations against the BDQ Test validation data | [latest release](https://github.com/FilteredPush/bdqtestrunner/releases/latest) |
| [bdq_workbench](https://github.com/FilteredPush/bdq_workbench) | Application | Runs BDQ Tests over Darwin Core data for a Use Case | [latest release](https://github.com/FilteredPush/bdq_workbench/releases/latest) |
| [bdq_usecase_builder](https://github.com/FilteredPush/bdq_usecase_builder) | Application | Authors Use Cases and Test definitions | [latest release](https://github.com/FilteredPush/bdq_usecase_builder/releases/latest) |
| [bdq_issue_to_csv](https://github.com/kurator-org/bdq_issue_to_csv) (this repository) | Application | Converts tdwg/bdq Test issues to a term-version CSV | [latest release](https://github.com/kurator-org/bdq_issue_to_csv/releases/latest) |
