# Versioning/scope of the grammars

Will also be used to keep track of gold standards, currently the documented scope is a proxy for what the gold standards should capture. Both grammars are always kept under the same version. For changes, see CHANGELOG.

## v2026.12.1

**Used for**: CoMputEL paper update

**Commit**: [1290710
](https://github.com/ELF-Lab/OjibweCG/commit/129071025f344652672dd1d4a5e4b08ad82f4728)

**FST**: ojibwemorph-v1.3.0

**Disambiguation**:
- All single-argument ambiguities should be parsed
- Coordinated argument disambiguation is in the dependency grammar
- Some verb order ambiguities are partially handled (e.g., ChCnj vs. Pcp)

**Dependency**:
Assigned dependencies:
- Core argument dependencies: `nsubj`, `obj`, `iobj`
- Non-core argument dependencies: `obl`
- Nominal modifier dependencies: `nummod`, `acl:relcl`
- Function word depeendencies: `det`
- Verbal modifier dependencies: `neg` (UDv1 convention, might change), `advmod`, `discourse`
- Coordination dependencies: `conj`, `cc`
- Misc + punctuation: `punct`, `root`, `dep`

Included dependencies without rules (might not apply to Ojibwe):
- Clausal arguments: `csubj`, `ccomp`

## v2026.05.1 (retroactively marked)

**Used for**: LREC paper submission

**Commit**: [5fd8d3a](https://github.com/ELF-Lab/OjibweCG/commit/5fd8d3aac3ce58050320af986a166fa0af50574a)

**FST**: [in commit]

**Disambiguation**:
- Single-argument ambiguities are parsed (no coordinated arguments)
- Verb order ambiguities not handled (e.g., ChCnj vs. Pcp)
- Other misc rules

**Dependency**:
Assigned dependencies:
- Core argument dependencies: `nsubj`, `obj`, `iobj`
- Non-core argument dependencies: `obl`
- Nominal modifier dependencies: `nummod`, `acl:relcl`
- Function word depeendencies: `det`
- Verbal modifier dependencies: `neg`, `advmod`, `discourse`
- Misc + punctuation: `punct`, `root`, `dep`

Included dependencies without rules:
- Clausal arguments: `csubj`, `ccomp`


