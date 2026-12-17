# Scope of the grammar 

Used for versioning purposes, and to keep track of the gold standards.

## Disambiguation

**v2026.12.1**:
- All single-argument ambiguities should be parsed
- Coordinated argument disambiguation is in the dependency grammar
- Some verb order ambiguities are not fully handled (e.g., ChCnj vs. Pcp)
  
## Dependency grammar

**v2026.12.1**:
Used dependencies:
- Core argument dependencies: `nsubj`, `obj`, `iobj`
- Non-core argument dependencies: `obl`
- Nominal modifier dependencies: `nummod`, `acl:relcl`
- Function word depeendencies: `det`
- Verbal modifier dependencies: `neg` (UDv1 convention, might change), `advmod`, `discourse`
- Coordination dependencies: `conj`, `cc`
- Misc + punctuation: `punct`, `root`, `dep`

Included dependencies without rules (might not apply to Ojibwe):
- Clausal arguments: `csubj`, `ccomp`


