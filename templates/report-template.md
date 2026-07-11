<!--
  HOW TO USE THIS TEMPLATE
  ========================
  1. Copy this file to a new location, e.g. drafts/<platform>/<project>-audit.md
  2. Replace all {{PLACEHOLDER}} values (Find in editor: {{)
  3. Update the Table of Contents links after adding/removing findings
  4. Delete unused severity sections (e.g. ## Gas) if you have no findings at that level
  5. Paste findings under the matching ## section using templates/layout.md
  6. Export to PDF: pandoc report.md -o report.pdf --resource-path=.:../

  Finding ID prefixes: [H-#] High | [M-#] Medium | [L-#] Low | [G-#] Gas | [I-#] Informational
-->

---
title: "{{PROTOCOL_NAME}} Audit Report"
author: Myth1call
date: {{REPORT_DATE}}
header-includes:
  - \usepackage{titling}
  - \usepackage{graphicx}
---

\begin{titlepage}
    \centering
    \begin{figure}[h]
        \centering
        \includegraphics[width=0.5\textwidth]{logo.png}
    \end{figure}
    \vspace*{2cm}
    {\Huge\bfseries {{PROTOCOL_NAME}} Audit Report\par}
    \vspace{1cm}
    {\Large Version {{REPORT_VERSION}}\par}
    \vspace{2cm}
    {\Large\itshape Myth1call\par}
    \vfill
    {\large \today\par}
\end{titlepage}

\maketitle

Prepared by: [Myth1call](https://github.com/Myth1call)

# Table of Contents
- [Table of Contents](#table-of-contents)
- [Protocol Summary](#protocol-summary)
- [Disclaimer](#disclaimer)
- [Risk Classification](#risk-classification)
- [Audit Details](#audit-details)
  - [Scope](#scope)
  - [Roles](#roles)
- [Executive Summary](#executive-summary)
  - [Issues found](#issues-found)
- [Findings](#findings)
  - [High](#high)
  - [Medium](#medium)
  - [Low](#low)
  - [Gas](#gas)
  - [Informational](#informational)

# Protocol Summary

**{{PROTOCOL_NAME}}** is a {{ONE_LINE_DESCRIPTION}}.

**Architecture.** {{DESCRIBE_MAIN_CONTRACTS, INHERITED_MODULES, EXTERNAL_DEPENDENCIES}}

**Core flows.** {{DESCRIBE_PRIMARY_USER_FLOWS — deposits, withdrawals, minting, governance, etc.}}

**Economics and incentives.** {{FEES, REWARDS, TOKENOMICS, TIMING_RULES}}

**Trust model.** {{WHO_USERS_TRUST — owner, keepers, oracles, governance}}

**Audit scope.** This review covers the in-scope Solidity under the paths listed in [Scope](#scope).

<!-- Delete subsections above that do not apply to the protocol. -->

# Disclaimer

I make all effort to find as many vulnerabilities in the code in the given time period, but hold no responsibility for the findings provided in this document. A security audit by the author is not an endorsement of the underlying business or product. The audit was time-boxed and the review of the code was solely on the security aspects of the Solidity implementation of the contracts.

# Risk Classification

|            |        | Impact |        |     |
| ---------- | ------ | ------ | ------ | --- |
|            |        | High   | Medium | Low |
|            | High   | H      | H/M    | M   |
| Likelihood | Medium | H/M    | M      | M/L |
|            | Low    | M      | M/L    | L   |

I use the [CodeHawks](https://docs.codehawks.com/hawks-auditors/how-to-evaluate-a-finding-severity) severity matrix to determine severity. See the documentation for more details.

# Audit Details

**The findings described in this document correspond to the following commit hash:**

Commit hash:
```
{{COMMIT_HASH}}
```

## Scope

```
{{SCOPE_TREE}}
```

Example:
```
./src/
 #-- Protocol.sol
 #-- libraries/
     #-- MathLib.sol
```

## Roles

- **{{ROLE_1_NAME}}:** {{ROLE_1_CAPABILITIES}}
- **{{ROLE_2_NAME}}:** {{ROLE_2_CAPABILITIES}}
- **Public users:** {{PUBLIC_CAPABILITIES}}

# Executive Summary

{{2–4_SENTENCES: overall risk posture, most important themes, deployment recommendation}}

**Conclusion:** {{CLEAR_GO_NO_GO_STATEMENT — e.g. "Protocol should not be deployed until High and Medium findings are remediated."}}

## Issues found

| Severity      | Count |
|---------------|-------|
| High          | {{H_COUNT}} |
| Medium        | {{M_COUNT}} |
| Low           | {{L_COUNT}} |
| Gas           | {{G_COUNT}} |
| Informational | {{I_COUNT}} |
| **Total**     | {{TOTAL_COUNT}} |

# Findings

## High

## Medium

## Low

## Gas

## Informational

