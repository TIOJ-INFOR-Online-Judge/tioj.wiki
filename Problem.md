# Problem Setting & Configuration

TIOJ provides a flexible problem setting and configuration system, allowing problem setters to define various aspects of a problem, including testdata, scoring, and special judge modes.

## Judge Model Overview

The judge process in TIOJ can be separated into 3 stages:

- Compilation stage: All the programs needed for judging are compiled, including the user's program, special judge program, and custom summary program. Errors in this stage will result in a CE or JCE verdict, and the Execution & Scoring stage will be skipped.
- Execution & Scoring stage: The user's program and special judge are executed on the testdata, with optional multi-stage execution. This determines the per-testdata score and verdict.
- Summary stage: The per-testdata scores and verdicts are aggregated into the final submission score and verdict.

![Judge Model Overview](tioj_judge_process.png)

## Multi-stage Problems

A multi-stage problem is a problem that consists of multiple stages, where the output of one stage will be used as the input for the next stage. Special judge could be set to run between execution stages and optionally validate / alter the output or abort the later stages. This allows enforcing a boundary between stages of a problem, which could be used in some special problem such as encode-decode problems.

The time limit is shared between all stages, but the special judge can override the `time_us` value to implement adaptive time limits.

Details of managing the flow of multi-stage problems could be found in the description of individual special judge modes in the [Special Judge Modes](#special-judge-modes) section.

### Problem Program

A "problem program" can be specified in multi-stage problems. It is a program that will be run in place of user's program in some stages. This could be used to run a custom program that needs standard judging procedure (e.g. to determine its own score and verdict).

The most common usage of this feature is to build a hacking problem, where the user should generate a testdata that can "hack" the problem program to cause it to finish with a non-AC verdict. Note that when setting up a hacking problem, the special judge must override the `time_us` to (problem TL - intended TL of the program being hacked) before the stage. Otherwise, the user can just run the program to near the TL to cause TLE on the program to be hacked because of the shared time limit.

## Special Judge Modes

TIOJ supports multiple special judge modes:

- [Default compare](#default-compare): Supports basic text comparison and floating point number comparison with a fixed tolerance.
- [Old-style special judge](#old-style-special-judge): Basic special judge format with an easy input/output format for common special judge functionalities.
- [New-style special judge](#new-style-special-judge): The most flexible special judge mode, supporting comprehensive information and powerful result override mechanics.
- [Polygon-style special judge](#polygon-style-special-judge): Special judge mode compatible with native [testlib](https://github.com/MikeMirzayanov/testlib/tree/6daa79fdc9c2b113be8d40f828e3dc81e67ce33d) / Polygon checker.
- [Kattis-style special judge](#kattis-style-special-judge): Special judge mode compatible with basic functionalities of [Kattis Problem Package Format](https://www.kattis.com/problem-package-format/spec/2025-09.html#output-validator).

### Common Notes: Special Judge Program

All special judge mode except for Default Compare requires a special judge program to be provided. The program can read the testdata input / output files, the user output file, as well as other metadata, and it should output the result in the format specified by the special judge mode.

For all special judge modes, a `TMPDIR` environment variable will be set to a temporary directory that can be used to store any temporary files needed during judging. The files within it will be kept between all stages in multistage problems with "Invoke special judge between stages" enabled, and thus can be used to pass information between stages.

For C++ special judge programs, the following headers will be available:
- `#include "testlib.h"`: The unmodified [testlib](https://github.com/MikeMirzayanov/testlib/tree/6daa79fdc9c2b113be8d40f828e3dc81e67ce33d) header file. Only compatible with Polygon-style special judge.
- `#include "testlib_tioj.h"`: Modified testlib compatible with New-style, Old-style and Polygon-style special judge modes. Provides the same API as the original testlib.
    - **Note**: Both `testlib.h` and `testlib_tioj.h` supports partial scoring and verdict / time / memory overriding in supported special judge modes. See [Polygon-style Special Judge](#polygon-style-special-judge) for details.
- `#include "validate.h"`: Validation helper from [Kattis Problem Tools repository](https://github.com/Kattis/problemtools/blob/v1.20260620/examples/different/output_validators/different_validator/validate.h). Only compatible with Kattis-style special judge.
- `#include "nlohmann/json.hpp"`: [JSON For Modern C++ library](https://json.nlohmann.me/) for parsing and generating JSON, especially useful in New-style special judge.

### Default Compare

This is the most basic special judge mode. It supports basic text comparison and floating point number comparison with a fixed tolerance. It can be configured through the arguments below:

- `line` (or simply left blank): Compare two files line-by-line. Two lines are considered matched if they are the same after removing all trailing whitespaces. Trailing lines containing only whitespaces are ignored. This is the behavior of old TIOJ.
- `strict`: Byte-wise comparison.
- `white-diff`: Compare two files line-by-line. Two lines are considered matched if the list of non-empty, whitespace-separated "words" is the same. Trailing lines containing only whitespaces are ignored. This is the behavior of CMS white-diff comparator.
- `float-diff [absolute/relative/absolute-relative] [threshold]`: Similar to `white-diff`, but two words are also considered matched if the answer is a floating-point number (specifically, parsable by `std::stold` and contains at least one of the following characters: `.eExXnN`), and the absolute and/or relative error of the user's output is less than or equal to the given threshold. The criteria is designed so that string and integer comparison is not affected by floating-point comparison logic and is equivalent to `white-diff`.
- `verbose`: Send a message indicating the incorrect output position to the user. Can be prepended to all the above options.

### Old-style Special Judge

This is the special judge mode supported by old TIOJ. The program will be provided the following arguments:
- `argv[1]`: path to user's output
- `argv[2]`: path to testdata input
- `argv[3]`: path to testdata output (answer)
- `argv[4]`: language (c++98/c++11/c++14/c++17/c++20/c90/c99/c11/c17/haskell/python2/python3)
- `argv[5]`: path to source code
- `argv[6]`: current stage number

Additional information is given via standard input. It contains 5 lines each with a single string:
- 1st line: original verdict (`NONE` if terminated normally)
- 2nd line: testdata index
- 3rd line: time (in us)
- 4th line: VSS (in KiB)
- 5th line: RSS (in KiB)

#### Notes
- After outputting 0, one can optionally output several space-separated `SPECJUDGE_OVERRIDE_[CMD] [VAL]` pairs to override the judge result. `[CMD]` can be one of `SCORE`, `VERDICT`, `TIME_US`, `VSS_KIB` or `RSS_KIB`, which overrides the score, verdict, time, VSS, or RSS with `[VAL]` respectively.
    - Overriding time in intermediate stages also changes the later stages' time value, and effectively changes the time limit of the remaining stages (calculated by TL - time value), so it is possible to set adaptive time limits using this behavior. Setting it to a negative value is allowed.
- If the problem is a multistage problem and "Invoke special judge between stages" is set, the special judge will be invoked after each stage is completed, and `argv[6]` will be the 0-based previously completed stage number (from 0 to [number of stages - 1], inclusive). For all intermediate stages, if the special judge outputs 0, the judging process will continue normally; otherwise, the final result will be WA and all the remaining stages will be skipped. Also, the file `argv[1]` can be overwritten, and it will be passed down to the next stage's input.
    - If the verdict is overriden in the intermediate stages, all the remaining stages will be skipped and the final result will be set to that verdict.

### New-style Special Judge

This is the most flexible judge mode. The program will be provided a metadata file whose path is <code>argv[1]</code>. See [Metadata File Format](#metadata-file-format) for its format. Then, the program should output a JSON object to stdout with the following fields (all fields are optional; see below for more details):

```json
{
  "verdict": "AC",
  "score": "1.35",
  "time_us": 123456,
  "vss_kib": 66888,
  "rss_kib": 44888,
  "message_type": "text",
  "message": "meow"
}
```

#### Notes
- For all intermediate stages in multistage problems, if `verdict` is given, it will be regarded as the final result and all the remaining stages will be skipped. If the judging process should continue normally, `verdict` should be an empty string. Also, the file `user_output_file` can be overwritten, and it will be passed down to the next stage's input.
- Omitting `verdict` is the same as using the value of `original_verdict`. In case that `original_verdict` is empty, the final verdict is WA if it is the last stage, or empty (continue normally) otherwise.
- `score` can be given by float or string. If omitted, it will be 100 if AC or 0 otherwise.
- `message_type` should be either `text` or `html`. In multistage problems (with special judge between stages), the message will be passed on to the next stage. No message will be displayed or passed to the next stage if either `message_type` or `message` is omitted. The maximum message length is 32 KiB.
- Specifying `time_us`, `vss_kib` or `rss_kib` will override the displayed time / memory value. Overriding `time_us` in intermediate stages also changes `current_time_us` and thus effectively changes the time limit of the remaining stages (calculated by TL - `current_time_us`), so it is possible to set adaptive time limits using this behavior. Setting `time_us` to a negative value is allowed.

### Polygon-style Special Judge

The special judge program will be treated as a [checker](https://codeforces.com/blog/entry/18431) using `testlib.h`.

#### Notes
- The message provided to `quitf` / `quitp` can optionally output several space-separated `SPECJUDGE_OVERRIDE_[CMD] [VAL]` pairs to override the judge result. `[CMD]` can be one of `VERDICT`, `TIME_US`, `VSS_KIB` or `RSS_KIB`, which overrides the verdict, time, VSS, or RSS with `[VAL]` respectively.
- To report partial scoring, one can use either `quitf(_pc(score*2), "msg")` or `quitp(score, "msg")`. By default any score greater or equal to 100 will be treated as AC, and WA otherwise; use `SPECJUDGE_OVERRIDE_VERDICT` to override the verdict if needed.
- Metadata file is provided through stdout, which can be used to get more information about the submission. See [Metadata File Format](#metadata-file-format) for its format.

### Kattis-style Special Judge

The special judge program will be treated as an output validator defined in [Kattis Problem Package Format](https://www.kattis.com/problem-package-format/spec/2025-09.html#output-validator).

#### Notes
- Currently only standard exit codes (42 = AC/continue, 43 = WA, others = JRE), `nextpass.in` (for multi-stage problems), `score.txt`, `score_multiplier.txt`, `judgemessage.txt` and `teammessage.txt` are supported. Other features such as `judgeimage` are ignored.
    - `score.txt` is treated as the per-testdata score (i.e. 100 * `score_multiplier`).
    - The start of `judgemessage.txt` can optionally contain several space-separated `SPECJUDGE_OVERRIDE_[CMD] [VAL]` pairs to override the judge result. `[CMD]` can be one of `VERDICT`, `TIME_US`, `VSS_KIB` or `RSS_KIB`, which overrides the verdict, time, VSS, or RSS with `[VAL]` respectively. Any other content in `judgemessage.txt` is ignored.
- `argv[3]` (the Kattis feedback directory) is the same as the `TMPDIR` environment variable. See [Common Notes](#common-notes-special-judge-program) for more details.
- `argv[4]` is the path to the metadata file, which can be used to get more information about the submission. See [Metadata File Format](#metadata-file-format) for its format.

### Metadata File Format

The metadata file is a JSON file with the following fields:

```json
{
  "input_file": "path_to_testdata_input",
  "answer_file": "path_to_testdata_answer",
  "user_output_file": "path_to_user_output",
  "user_code_file": "path_to_user_source_code",
  "problem_id": 1234,
  "submission_id": 123456,
  "contest_id": -1,
  "submitter_id": 123,
  "submitter_name": "username",
  "submitter_nickname": "nickname",
  "submission_time": 1656430000000000,
  "compiler": "c++14/python2/etc.",
  "testdata_index": 0,
  "current_stage": 0,
  "original_verdict": "TLE",
  "message_type": "",
  "message": "",
  "tempdir": "path_to_tempdir",
  "limits": {
    "time_us": 1000000,
    "vss_kib": 262144,
    "rss_kib": 0,
    "output_kib": 262144
  },
  "stats": {
    "exit_code": 0,
    "real_us": 512345,
    "user_us": 412345,
    "sys_us": 98765,
    "max_vss_kib": 80004,
    "max_rss_kib": 68488
  }
}
```

#### Notes
- `original_verdict` will be an empty string if user's program terminated normally.
- `contest_id` will be -1 if it is not a contest submission.
- `submission_time` is the creation time of the submission, given by microseconds after UNIX epoch.
- For multistage problems, `current_time_us` is the total CPU time (user + sys) of all stages, while stats is the execution stats of the recently finished stage.
- For multistage problems with "Invoke special judge between stages" set, the special judge will be invoked after each stage is completed, and `current_stage` will be the 0-based recently finished stage number (from 0 to [number of stages - 1], inclusive).
- `tempdir` is the same as the `TMPDIR` environment variable. See [Common Notes](#common-notes-special-judge-program) for more details.
