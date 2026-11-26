# Quantum basics — notes

Source of truth for [`deep-basics-notebook.html`](deep-basics-notebook.html).
Built from sessions on 14–26 Nov 2026 (Lindblad derivation, Born rule, projectors,
Kraus operators, T1/T2, benchmarking, error correction, gates, complexity). The page is a notebook of short cards rather than one concept per page;
split it into separate pages later if it grows.

Each card: a statement to say out loud, why it is true, one worked example, a recall question.

## Measurement

- **M1 Amplitude = overlap.** ⟨m|ψ⟩ is a dot product. Example: ⟨0|+⟩ = 1/√2.
- **M2 The sandwich builds itself.** p(m) = |⟨m|ψ⟩|² = ⟨m|ψ⟩*·⟨m|ψ⟩ = ⟨ψ|m⟩⟨m|ψ⟩ = ⟨ψ|P_m|ψ⟩.
- **M3 Projector = yes/no question.** Eigenvalues 1 and 0; P² = P, P† = P.
- **M4 Mixed state = a bag.** Classical chance pᵢ (never squared) × quantum chance given ψᵢ.
  Bag 25% |1⟩, 75% |+⟩ → p(0) = 3/8.
- **M5 Why the trace.** ⟨ψ|A|ψ⟩ = tr(A|ψ⟩⟨ψ|) (cyclic), so the bag becomes tr(Pρ).
  ρ = [[3/8, 3/8], [3/8, 5/8]], tr(P₀ρ) = 3/8.
- **M6 Coherence is basis-dependent.** Off-diagonals = interference; only questions that are
  not diagonal in ρ's basis read them. tr(P₊ρ) = 7/8 (½ without coherences).
- **M7 Projector vs observable.** Same formula tr(X·ρ): projector → probability, observable
  → average. O = Σ λ P. ⟨Z⟩ = 3/8 − 5/8 = −1/4. Born 1926; von Neumann 1927–32; Gleason 1957.
- **M8 The state is ρ itself.** The matrix is coordinates. Same ρ in the ± basis:
  [[7/8, −1/8], [−1/8, 1/8]]. Basis-free: eigenvalues ≈ 0.895, 0.105; purity 13/16; |r| = √10/4.

## Channels and Kraus operators

- **K1** Each K is one possible outcome; only the set keeps trace (Σ K†K = I). One K → unitary.
- **K2** Kraus operators depend on the time window; rates do not.
- **K3** Memory breaks "same channel every step", not the Kraus form. Trotter = trick, Markov = assumption.
- **K4** Depolarizing → centre; amplitude damping → |0⟩; phase damping → Z axis.

## Lindblad: what to take away

- **L1 Rotation plus loss, no memory.** dρ/dt = −i[H, ρ] + Σₖ γₖ (Lₖ ρ Lₖ† − ½ Lₖ†Lₖ ρ − ½ ρ Lₖ†Lₖ).
  H generates the unitary; the jump term moves the state; the −½ terms keep the trace at 1.
- **L2 One tiny step.** K₀ = I + M·dt; Kₖ = √(γₖ dt)·Lₖ (rate × time = probability).
- **L3 Loss fixed, rotation free.** M = A + iB; trace preservation fixes A = −½ Σ γₖ Lₖ†Lₖ;
  B is free and equals −H. σ₋ = X/2 + i·Y/2.
- **L4 Choose the jump.** Relaxation: L = σ₋. Dephasing: L = Z.

## T1 and T2 (ρ = [[ρ₀₀, ρ₀₁], [ρ₁₀, ρ₁₁]], H = 0)

- **T1 Amplitude damping (L = σ₋, rate γ).** ρ₁₁(t) = ρ₁₁(0)e^(−γt); ρ₀₀(t) = 1 − ρ₁₁(0)e^(−γt);
  ρ₀₁(t) = ρ₀₁(0)e^(−γt/2). T1 = 1/γ, T2 = 2T1.
- **T2 Phase damping (L = Z, rate γᵩ).** Populations constant; ρ₀₁(t) = ρ₀₁(0)e^(−2γᵩt). T2 = 1/(2γᵩ).
- **T3 Both.** 1/T2 = 1/(2T1) + 2γᵩ, so T2 ≤ 2T1 (equal only with no pure dephasing).
- **T4 T1 is a time constant.** Each T1 leaves 37% (e^(−1)); time to reach fraction f = T1·ln(1/f)
  (50% → 0.69 T1, 1% → 4.6 T1). Rate γ = 1/T1 is the same information; rates add.
- **T5 Decay probability.** p(t) = 1 − e^(−t/T1) (standard: p = decay). T1 = t = 100 µs → p = 0.63.
  Kraus E₀ = [[1,0],[0,√(1−p)]], E₁ = [[0,√p],[0,0]]; short time p ≈ γ·dt (L2).
- **T6 How IBM measures.** T1: inversion recovery (prepare |1⟩, wait τ, measure, fit A·e^(−τ/T1)+B).
  T2: Hahn echo (|+⟩, τ/2, X, τ/2, measure X). Without the X: Ramsey → T2* < T2.
  Values drift daily (two-level-system defects = environment with memory).

## Benchmarking

- **B1 Standard RB.** m random Cliffords + inverse; F(m) = A·p^m + B (A, B absorb SPAM);
  r = (d−1)(1−p)/d; one qubit p = 0.998 → r = 0.001. Clifford twirl → depolarizing → one exponential.
- **B2 Interleaved RB.** Insert gate G after each Clifford → p_G; r_G ≈ (d−1)(1 − p_G/p)/d (an estimate).
- **B3 Cycle benchmarking.** Pauli twirl around one cycle; each Pauli decays as λ_P^m; process
  fidelity = average λ_P. RB, IRB, CB all assume Markov noise → single exponential; memory breaks it.

## Error correction (running example: 3-qubit bit-flip code)

- **Q1 Knill–Laflamme.** P Eᵢ†Eⱼ P = αᵢⱼ P. For {I, X₁, X₂, X₃}: α = identity (each error has its
  own room). Errors keep codewords orthogonal and affect every codeword the same way.
- **Q2 Diagonalise α.** α is Hermitian → a unitary makes it diagonal; new errors Fₖ describe the
  same noise. Fₖ P = √dₖₖ Uₖ P; Pₖ = Uₖ P Uₖ†; recovery Rₖ = P Uₖ†.
- **Q3 Paulis are enough; n ≥ 5.** Any error = c₀I + c₁X + c₂Y + c₃Z; KL is linear; syndrome
  collapses the sum. Hamming bound 2(1 + 3n) ≤ 2ⁿ: n = 4 → 26 > 16; n = 5 → 32 = 32 (perfect code).
- **Q4 Stabilizer = a check.** Z₁Z₂, Z₂Z₃ pass only |000⟩, |111⟩; P = Π (I + gᵢ)/2;
  dimension 2^(n − r). Generators: Z₁Z₂·Z₂Z₃ = Z₁Z₃.
- **Q5 Normalizer.** Detected if the error anticommutes with some check (odd X/Z clashes).
  In N(S) but not S → logical error (X₁X₂X₃). Distance d corrects (d − 1)/2 errors.

## Postulates (added 26 Nov 2026)

- **A1 State, evolve, measure, combine.** Unit vector (ρ ≥ 0, tr ρ = 1); unitary U = e^(−iHt)
  (ρ → UρU†); Born rule p(m) = tr(Mₘ†Mₘρ), Σ Mₘ†Mₘ = I; tensor product. No-cloning ← linearity;
  Kraus/Lindblad ← rules 2 + 4 then trace out the environment. Rule 2 is for closed systems only.

## Gates

- **G1 Pauli facts.** X² = Y² = Z² = I; XY = iZ, YZ = iX, ZX = iY; XZ = −ZX; HXH = Z.
  Z|0⟩ = |0⟩ (only |1⟩ changes sign).
- **G2 Rotation gates.** e^(−iθP/2) = cos(θ/2)·I − i·sin(θ/2)·P since P² = I.
  Rz(θ) = diag(e^(−iθ/2), e^(iθ/2)); P(θ) = e^(iθ/2)·Rz(θ); S = P(π/2), T = P(π/4); Rz(π) = −iZ.
- **G3 ZZ gate.** RZZ(θ) = CNOT · Rz(θ) on target · CNOT; first CNOT stores the parity a ⊕ b.
  Same bits → e^(−iθ/2), different → e^(+iθ/2). QAOA MaxCut cost layer; KAK block with c = 0 → 2 CNOTs.
- **G4 Clifford is easy.** Cliffords map Paulis to Paulis → track n labels, not 2ⁿ amplitudes
  (Gottesman–Knill). Bell state: {ZI, IZ} → H → {XI, IZ} → CNOT → {XX, ZZ}. T X T† = (X+Y)/√2 breaks it.

## Computation

- **C1 P, NP, salesman.** 4 cities, shortest tour 8; tours grow 3 → 181,440 → 6 × 10¹⁶.
  Yes/no "tour ≤ 9?" is fast to check (NP); "is 8 shortest?" is not (NP-hard).
  NP-complete = universal adapter; one fast → P = NP.
- **C2 BQP, QMA.** P/NP = classical solve/check; BQP/QMA = quantum solve/check. Shor: factoring
  in BQP; Grover only √N. Ground energy of local H is QMA-complete → VQE is a heuristic.
  Proven P ⊆ BPP ⊆ BQP ⊆ PSPACE; NP vs BQP unknown.
