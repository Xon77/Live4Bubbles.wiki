# Notes on AI in the Development of Live 4 Bubbles

## Overview

The development of **Live 4 Bubbles** (and its companion tool **Fizzy Hydra**) has been significantly enhanced through the use of **AI-assisted coding**, also known as "vibe coding". This page documents the approach, tools, and philosophy behind using AI in this project.

## Philosophy: AI as an Upstream Assistant

A core principle in this project is that **AI is used upstream in the development process, never in real-time performance**. This distinction is crucial:

- **Upstream**: AI helps write, optimize, and improve the code that creates the tools
- **Performance**: The live coding performance remains a purely human gesture, with all its imperfections and spontaneity

This approach preserves the authenticity of the performative gesture while benefiting from AI's capabilities for code generation, optimization, and problem-solving.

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

## Use Cases in Live 4 Bubbles Development

### 1. Code Improvement and Optimization

AI assists in:
- Optimizing SuperCollider code for better performance
- Improving Haskell/Tidal Cycles pattern definitions
- Refactoring for clarity and maintainability

### 2. Feature Development

New features developed with AI assistance:
- Multi-track control system architecture
- Parameter management systems
- GUI layout and interaction design
- OSC/MIDI controller integration

### 3. Pattern and Effects Database

AI helps with:
- Analyzing existing pattern structures
- Generating variations of rhythmic and sonic patterns
- Organizing and classifying effects (122 effects, 264 functions)
- Creating coherent style-based variations

### 4. Visual System Integration (Fizzy Hydra)

As mentioned in [Fizzy Hydra acknowledgements](https://github.com/Xon77/FizzyHydra), Claude Code was instrumental in developing the visual sequencing system, including:
- Hydra visual code generation
- Sequencer control mechanisms
- Interactive visual sequence creation

### 5. Sound Sample Classification

Exploring AI-assisted classification systems for:
- Organizing sound samples by sonic characteristics (timbre, envelope, spectrum)
- Creating intuitive navigation systems
- Automatic tagging and categorization

### 6. Documentation and Knowledge Sharing

AI assists in:
- Writing clear documentation
- Creating tutorials and examples
- Structuring wiki pages
- Explaining complex concepts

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

- **Model Training**: Fine-tuning open source models on the project's codebase
- **Pattern Generation**: Deep exploration of AI-generated Tidal patterns
- **Performance Tools**: Creating AI-assisted (but not AI-driven) performance aids
- **Community Sharing**: Documenting methodologies for other artists

### Research Questions

- How do open source models compare to proprietary ones for live coding development?
- What are the best practices for AI-assisted live coding tool development?
- How can AI help bridge different domains (sound, visuals, spatial audio)?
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
