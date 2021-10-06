## Environment

* Ubuntu 20.04

* Java 11 (Tested IntelliMerge on Java 8 and Java 11 for error-prone, storm, and junit and got the same results)

* Git 2.18.0

## Changes

### [IntelliMerge.java](https://github.com/max-ellis/IntelliMerge/blob/evaluation/src/main/java/edu/pku/intellimerge/client/IntelliMerge.java)

* [Line 343-408](https://github.com/max-ellis/IntelliMerge/blob/5966f75265124221f2429b8dd9b826bbfaea71e1/src/main/java/edu/pku/intellimerge/client/IntelliMerge.java#L343): Add `mergeBranchesForRefMergeEvaluation` to take commit hashes as input instead of branch names. (Purpose for change: We would like to evaluate on all merged files to determine if any tool reports additional false positives or false negatives. We would also like to see if any tool reports real conflicts that Git misses. Using the commit hashes instead of the branch names allows us to run IntelliMerge on any merge scenario without using a pre-processing step.)

### [SimilarityAlg.java](https://github.com/max-ellis/IntelliMerge/blob/evaluation/src/main/java/edu/pku/intellimerge/util/SimilarityAlg.java)

* [Line 171-173](https://github.com/max-ellis/IntelliMerge/blob/5966f75265124221f2429b8dd9b826bbfaea71e1/src/main/java/edu/pku/intellimerge/util/SimilarityAlg.java#L171): Add check to handle NaN error. (Several merge scenarios failed to merge because of a NaN exception, this is fixed in commit [`f4b5166a`](https://github.com/max-ellis/IntelliMerge/tree/f4b5166abbd7dffc2040b819670dad31a6b89ae0).)

### [SourceFileCollector.java](https://github.com/max-ellis/IntelliMerge/blob/evaluation/src/main/java/edu/pku/intellimerge/io/SourceFileCollector.java)

* Replace SourceFileCollector with the 1.0.8 version. (IntelliMerge-1.0.7 file collector was only collecting a couple of files. The IntelliMerge-1.0.8 file collector seems to collect the necessary files to merge.)

* [Line 144-145](https://github.com/max-ellis/IntelliMerge/blob/5966f75265124221f2429b8dd9b826bbfaea71e1/src/main/java/edu/pku/intellimerge/io/SourceFileCollector.java#L144): Remove additional file separator causing "path//x". (In some cases, the path would have two consecutive file separators which led to errors. Removing the additional file separator fixed this issue.)

* [Line 375-399](https://github.com/max-ellis/IntelliMerge/blob/evaluation/src/main/java/edu/pku/intellimerge/io/SourceFileCollector.java#L375): Update constructor to use commit hashes and add method `generateMergeScenarioFromCommits`. (This change collects the files from the provided commits.)

### [build.gradle](https://github.com/max-ellis/IntelliMerge/blob/evaluation/build.gradle)

* We updated the dependencies to resolve dependency conflicts with RefactoringMiner-2.1.

## Steps to replicate

1. Use [RefConfMiner](https://github.com/Symbolk/RefConfMiner) [`127cadb7`](https://github.com/Symbolk/RefConfMiner/tree/127cadb7402d3e2f790cc6edc35035000d0e695d) to gather merge scenarios with refactoring-related conflicts from the [IntelliMerge dataset](https://github.com/Symbolk/IntelliMerge-data) for each project.

* Manually input the project ID and the project name for each project in [data_resolver.py](https://github.com/Symbolk/RefConfMiner/blob/127cadb7402d3e2f790cc6edc35035000d0e695d/stats/data_resolver.py#L375) on line 375..

2. Use the output file from RefConfMiner as input for [MergeScenarioMiner [Artifact] `7177b8d1`](https://github.com/Symbolk/MergeScenarioMiner/tree/7177b8d1740ecb4fc5f1475542319d6c8bffeb16) to collect the base, left, and right files for each conflicting file reported by Git.

* Manually input the project name, project url, and the file obtained from RefConMiner in [main.py](https://github.com/Symbolk/MergeScenarioMiner/blob/7177b8d1740ecb4fc5f1475542319d6c8bffeb16/main.py) after line [200](https://github.com/Symbolk/MergeScenarioMiner/blob/7177b8d1740ecb4fc5f1475542319d6c8bffeb16/main.py#L201).

3. Use `ApiClient.processDirectories` in a java application to replay the merge scenario using the source files collected in step 2 as input. 

## Conflicts

### Description

IntelliMerge reported 2,947 more conflicts in our replication than were reported in your paper. Since we only know what your results are at the project level, we could not investigate how the results differ for each merge scenario. We investigated the conflicts within merge scenarios and found that several conflicts were strictly annotation, comment, or import related which are similar to the examples below. 

### Annotations

```
<<<<<<
@Override
======
>>>>>>
```

### Imports

```
<<<<<<
import java.util.HashSet;
======
>>>>>>
```

### Comments

```
<<<<<<
/*
 * Comment Block
 */
======
>>>>>>
```