# Authority Collapse Mode
## Boundary Re-Derivation Authorization Model

### Axiom

**Boundary recomputation dominates delegation semantics.**

Delegation grammar describes how scope moves through an agent chain.  
Re-derivation determines whether authority exists at an execution boundary.

Scope may propagate.  
Authority does not.

---

### Model

Authority Collapse Mode defines an execution model in which authority is **re-derived at every execution boundary**.

Authority is never inherited from prior hops.

At each boundary:

authority = derive(canonical_snapshot)

If derivation fails, authority collapses.

Collapse is not containment.  
Collapse is a **non-derivation event**.

Re-derivation is **local recomputation from canonical snapshot inputs** and does not require a network round-trip.

---

### Canonical Boundary Snapshot

Authority must be recomputable from canonical inputs frozen at the execution boundary.

Minimum boundary inputs:

• Identity binding inputs  
• Canonical policy state hash  
• Admissibility state  
• Tool constraints  
• Override scope (if present)

All inputs must validate under the current canonical policy state.

Failure of any input results in **authority collapse**.

The snapshot input set represents the **minimum boundary state required for authority re-derivation**.  
Implementations may extend this set provided the invariant of independent boundary recomputation is preserved.

---

### Override Scope

Override scope is not contextual policy state.

Override scope is a **separately signed boundary artifact**.

Override scope must include:

• explicit scope declaration  
• explicit resource constraints  
• explicit expiration (if temporal)  
• cryptographic signature by an authorized identity  
• binding to the canonical policy state hash

Override scope **does not propagate across boundaries**.

It must re-derive at each execution boundary.

If policy state changes, override scope fails unless re-signed under the updated policy state.

---

### Collapse Semantics

Authority exists only when all canonical inputs successfully re-derive.

If any input fails validation:

authority = 0

There is no fallback to delegated trust continuity.

---

### Contamination Model

Authority Collapse Mode assumes **boundary sufficiency**.

Chain history does not determine authority.

Authority must materialize entirely from canonical boundary inputs.

A compromised intermediate agent cannot forward authority through curated state.  
If contamination appears in canonical inputs, collapse occurs at that boundary.

The attack surface therefore shifts from delegation continuity to **snapshot completeness**.

---

### Deployment Context

**Scope Decay**

Delegated authority propagation with narrowing permissions.  
Containment is probabilistic between hops.

**Authority Collapse Mode**

Boundary re-derivation of authority.  
No delegated execution window exists.

Recommended for:

• irreversible actions  
• sensitive resource access  
• high-assurance autonomous systems

---

### Invariant

Authority must be recomputable without delegated trust continuity.

If authority depends on inherited delegation state, collapse semantics are violated.

---

### Attribution

Author: **Steven Kyle Hensley (Stevil)**  
Contribution: **Authority Collapse Mode specification**

Developed during architectural discussion on authorization models for multi-agent AI systems and proposed as an extension to the Trust Chain Protocol framework.
