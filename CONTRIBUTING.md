# Contributing to MindLedger for Real Estate

Thank you for your interest in contributing to MindLedger for Real Estate. This project is a modular, AGPL-3.0+ licensed real estate operating system designed to evolve through community-driven innovation, strict compliance enforcement, and AI-assisted system integrity management.

All contributions help expand a platform that integrates CRM, marketing, listings, accessibility, analytics, and real estate operations into a unified system.

---

# 📌 Code of Conduct

By participating in this project, you agree to:

- Maintain a respectful and professional environment  
- Avoid discriminatory language or practices  
- Follow fair housing, privacy, and accessibility principles  
- Respect licensing and attribution requirements  
- Prioritize system integrity and security in all contributions  

---

# 🧠 Contribution Principles

All contributions must align with the following system principles:

## 1. Modular Design
- Features must be self-contained modules where possible  
- No module should break core system integrity  
- Modules must be removable without system failure  

## 2. Compliance First
- Fair Housing compliance is mandatory  
- ADA accessibility compliance is required  
- FTC advertising rules must be respected  
- Local/state real estate laws must be considered in design  

## 3. Security First
- No insecure data handling patterns  
- All sensitive data must be encrypted  
- Authentication and authorization must be preserved  
- No bypassing of audit logging systems  

## 4. Accessibility First
- Voice-on-demand compatibility encouraged  
- Screen reader compatibility required for public modules  
- Clear semantic structure for all UI components  

---

# 🧩 Module Contribution Guidelines

When contributing a module:

- Define module purpose clearly  
- Provide API boundaries  
- Ensure compatibility with MOLTBOT (WebGuard and AgentDesk)  
- Include fallback behavior if dependencies are missing  
- Ensure logging and audit hooks are included  
- Ensure configuration is customizable by agents  

---

# 🤖 MOLTBOT INTEGRATION REQUIREMENT

All new features must support:

- WebGuard MOLTBOT (public-facing system assistance)  
- AgentDesk MOLTBOT (agent-side operations and automation)  

This includes:

- Natural language interaction compatibility  
- Voice-on-demand support where applicable  
- Compliance validation hooks  
- System integrity checks before execution  

---

# 🔄 Testing Requirements

Before submission:

- Verify module does not break existing CRM, CCC, or listing systems  
- Confirm no data corruption risk exists  
- Validate accessibility compliance (where applicable)  
- Test role-based permissions  
- Ensure rollback compatibility  

---

# 📦 Pull Request Requirements

All pull requests must include:

- Clear description of changes  
- Module impact explanation  
- Any new dependencies  
- Security considerations  
- Compliance considerations (if applicable)  
- Screenshots or usage examples (if UI-related)  

---

## License & Notice Requirements

MindLedger for Real Estate is released under the **GNU Affero General Public License v3.0 or later (AGPL-3.0+)**.   
By contributing to this project, you agree that your contributions will also be released under this license.

Please note the following:

- All contributions must comply with the **AGPL-3.0+** terms.  
- Under **Section 7** of the license, all redistributions, forks, and derivative works must preserve attribution to:  
  **Roxanne Ardary** and **[roxanneardary.com](https://www.roxanneardary.com/)**.  
- MindLedger for Real Estate specificiations are free to use with attribution. A Specification Branding License can be negotiated upon request. [https://roxanneardary.com/mindledger-for-real-estate/](https://roxanneardary.com/mindledger-for-real-estate/)  
- The project's **notice.md** file tracks attribution requirements and contributor acknowledgments.  
  Any update that adds new contributors or modifies attribution should also update `notice.md`.  
- When submitting a pull request, ensure that any new files maintain the attribution headers where applicable.  
- Network-deployed versions of this software must also remain fully AGPL-3.0+ compliant, including exposure of source code modifications when applicable under the license.  

For full legal details, refer to the AGPL-3.0+ license and the project's `notice.md` file.

---

# 🤝 How to Contribute

1. Fork the repository  
2. Create a feature branch  
3. Implement changes following modular design principles  
4. Ensure compliance and security checks pass  
5. Submit a pull request with full documentation  

---

# 🎯 Final Notes

Contributors are encouraged to think in terms of:

- Systems, not features  
- Modules, not pages  
- Compliance-first architecture  
- Accessibility-first design  
- AI-integrated workflows  

MindLedger is a living system that evolves continuously through responsible contribution and structured modular growth.

**Open Arsenal Hub**  
[https://gitlab.com/Roxanne_Ardary/open-arsenal-specs](https://gitlab.com/Roxanne_Ardary/open-arsenal-specs) 