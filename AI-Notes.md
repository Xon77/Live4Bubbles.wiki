# Notes on AI in the Development of Live 4 Bubbles and Fizzy Hydra

## Overview

Contrary to **Fizzy Hydra**, which was developed with significant AI assistance through "vibe coding", **Live 4 Bubbles** has made very minimal use of AI in its development. This page documents the actual role of AI in both projects and clarifies the extent of its usage.

## Actual Usage of AI in Live 4 Bubbles

**Live 4 Bubbles** development has been **primarily manual**, with minimal AI assistance:

- **Concept and Design**: 0% AI - Entirely human-conceived
- **SuperCollider Code**: 0% AI - All written manually
- **Haskell/Tidal Code**: ~20% AI - Minimal assistance, mostly manual
- **Documentation (README)**: ~20% AI - Some initial help, but everything was subsequently modified and corrected

The architecture, logic, and implementation of Live 4 Bubbles are the result of traditional programming work without significant AI intervention.

## AI Usage in Fizzy Hydra

In contrast, **Fizzy Hydra** was developed with much more extensive use of "vibe coding" (AI-assisted development):

- **Control Logic**: Human-conceived
- **Implementation**: Significant AI assistance for code generation
- **Visual Sequencing System**: Developed with Claude Code assistance

As acknowledged in the [Fizzy Hydra repository](https://github.com/Xon77/FizzyHydra), AI played a substantial role in accelerating development and implementing features.

## Philosophy: AI as an Upstream Assistant (When Used)

When AI is used in tool development, a core principle is maintained: **AI is only used upstream in the development process, never in real-time performance**.

- **Upstream**: AI may help write, optimize, and improve the code that creates the tools
- **Performance**: The live coding performance remains a purely human gesture, with all its imperfections and spontaneity

This approach preserves the authenticity of the performative gesture.

## Tools Used

### Claude Code (Anthropic)

**Claude Code** has been the primary AI assistant used in developing Live 4 Bubbles and Fizzy Hydra. It has proven particularly effective for:

- **Code generation**: Creating new features and functions
- **Optimization**: Improving algorithm efficiency
- **Debugging**: Identifying and fixing bugs
- **Documentation**: Helping structure and write documentation
- **Refactoring**: Restructuring code for better maintainability

### Future Exploration: Open Source Models via Ollama

In alignment with the project's open source philosophy (CC BY-NC-SA 4.0), there is a strong interest in exploring **open source AI models** through tools like [Ollama](https://ollama.ai/).

Goals for open source AI exploration:
- Compare performance with proprietary models like Claude
- Ensure the entire development pipeline can remain open source
- Contribute findings back to the community
- Maintain independence from proprietary services

## Limited AI Use Cases in Live 4 Bubbles

### 1. Minor Haskell/Tidal Code Assistance

Minimal AI assistance was used for some Haskell code, representing around 20% of the codebase. All suggestions were reviewed, tested, and often modified.

### 2. README Documentation

Some initial assistance with README structure and wording (~20% of content), but all text was subsequently reviewed, corrected, and rewritten to accurately reflect the project.

### 3. SuperCollider Development

**Zero AI assistance.** All SuperCollider code was written manually, including:
- Multi-track control system architecture
- Parameter management systems
- GUI layout and interaction design
- OSC/MIDI controller integration

### 4. Concept and Design

**Zero AI assistance.** The entire concept, vision, and architecture of Live 4 Bubbles emerged from human creativity and experience with:
- Live 4 Life (spatial audio system developed since 2011)
- SuperCollider expertise accumulated over years
- Live coding practice and community knowledge

## Significant AI Use in Fizzy Hydra

In contrast, **Fizzy Hydra** benefited substantially from AI assistance:

As mentioned in [Fizzy Hydra acknowledgements](https://github.com/Xon77/FizzyHydra), Claude Code was instrumental in developing:
- Hydra visual code generation
- Sequencer control mechanisms
- Interactive visual sequence creation
- Implementation of various algorithms

## Integration with tidal-looper

The project is exploring integration with [tidal-looper](https://github.com/thgrund/tidal-looper) to capture and loop sounds in real-time, adding a "living" dimension where environmental sounds and voice become performance material. AI could help analyze these captures to suggest appropriate treatments.

## Experimental Approaches

### Pattern Database Construction

Experimenting with:
- Analyzing pattern databases from other livecoders available online
- Transcribing classical pieces (e.g., Erik Satie's Gnossiennes and Gymnopédies) into Tidal patterns
- Using AI to reconstruct and analyze these patterns
- Generating stylistically coherent new patterns

### Vibe Coding Workflow

The typical "vibe coding" workflow:
1. **Conceptualize** the desired feature or improvement
2. **Dialogue** with AI to explore implementation approaches
3. **Generate** initial code with AI assistance
4. **Test** and evaluate the generated code
5. **Refine** through iterative feedback with AI
6. **Integrate** the finalized code into the project
7. **Document** the process and results

## Challenges and Considerations

### Maintaining Artistic Control

While AI is a powerful tool, the artist maintains full creative control:
- All AI-generated code is reviewed and modified
- Artistic decisions remain human-driven
- The performance itself is never AI-generated

### Balancing Efficiency and Understanding

Important to:
- Understand the code AI generates, not just copy it
- Learn from AI's approaches and techniques
- Build genuine expertise alongside AI assistance

### Open Source Commitment

Challenges in using proprietary AI tools:
- Desire to align development tools with project values
- Need to explore and document open source alternatives
- Share findings with the community

## Future Directions

### Planned Explorations

While **Live 4 Bubbles** was developed mostly without AI, future work may explore:

- **Pattern Generation**: Using AI to analyze and generate Tidal patterns
- **Sample Classification**: AI-assisted organization of sound libraries
- **Pattern Database Construction**: Analyzing patterns from other livecoders and transcribing classical pieces (e.g., Erik Satie's Gnossiennes and Gymnopédies)
- **Open Source Models**: Exploring tools like Ollama for open source AI assistance
- **Performance Tools**: Creating AI-assisted (but not AI-driven) performance aids

The goal would be to experiment with AI **upstream** (for tool building and database creation) while keeping performance itself purely human.

### Research Questions

- How do open source models compare to proprietary ones for live coding development?
- What are the best practices for AI-assisted live coding tool development?
- How can AI help with pattern analysis and database organization without replacing human creativity?
- What ethical considerations arise in AI-assisted artistic tool creation?

## Contribution and Sharing

In the spirit of open source:
- All AI-assisted development methodologies will be documented
- Successful approaches will be shared with the community
- Datasets and training approaches will be made available
- Findings will be published for other artists to learn from

## Related Resources

- [Fizzy Hydra](https://github.com/Xon77/FizzyHydra) - Visual sequencing system developed with vibe coding
- [Live 4 Life](https://github.com/Xon77/Live4Life) - Spatial audio performance system
- [Sporobole Chantier IA 3 Application](https://github.com/Xon77/Live4Bubbles/wiki) - Residency proposal focusing on AI tool development

---

**Last Updated**: 2025

**Note**: This is a living document that will be updated as the project evolves and new AI-assisted development approaches are explored.
