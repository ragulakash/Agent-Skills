# Agent-Skills
A skill is a directory containing a SKILL.md file with metadata (name, description) in frontmatter and instructions below.

| **Field** | **Required** | **Constraints** |
| :--- | :--- | :--- |
| **`name`** | Yes | Maximum 64 characters. Lowercase letters, numbers, and hyphens only. Must not start or end with a hyphen. |
| **`description`** | Yes | Maximum 1024 characters. Must be non-empty and describe what the skill does and when to use it. |
| **`license`** | No | License name or reference to a bundled license file. |
| **`compatibility`** | No | Maximum 500 characters. Specifies environment requirements, such as intended product, system packages, and network access. |
| **`metadata`** | No | Arbitrary key-value mapping for additional metadata (string keys and string values). |
| **`allowed-tools`** | No | Space-separated string of pre-approved tools the skill may use. (Experimental) |
