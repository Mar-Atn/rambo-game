# CLAUDE CODE PROCESS CHARTER

**Upload this for any project - general development discipline**

---

## 📋 MANDATORY DEVELOPMENT RULES

### **File Management**
- **Single source of truth** - one main project file only
- **Before major changes**: Create backup in /versions/ folder AND Git commit
- **File naming**: project-v[X]-[phase]-working.[ext]
- **Never create**: duplicate main files, test versions, or variants

### **Version Control (Git)**
- **Git repository required** - initialize if not present
- **Commit before phases**: `git commit -m "Phase X start: Clean baseline"`
- **Commit after milestones**: `git commit -m "Phase X progress: [description]"`
- **Tag phase completions**: `git tag "phase-X-complete"`
- **Clean working tree** maintained - commit regularly

### **Development Phases**
- **Sequential development only** - complete current phase before next
- **Phase gate reviews** required before transitions
- **Git commit + tag** at each phase completion
- **Full testing** after each phase

### **Quality Gates**
- Test functionality after every major change
- Application must launch without errors
- Maintain performance standards throughout
- All features immediately functional (no placeholders)

---

## 🛠️ SUB-AGENT COORDINATION

### **Agent Usage Rules**
- **ONE agent active per task** - no parallel development
- **Explicit invocation** - always use @agent-name [task]
- **Sequential handoffs** - complete current work before next agent
- **Project manager coordinates** integration and conflicts

### **Phase Transition Protocol**
1. Complete all current phase deliverables
2. Test full application functionality
3. **Git commit**: `git add . && git commit -m "Phase X complete: [summary]"`
4. **Git tag**: `git tag "phase-X-complete"`
5. Create version backup in /versions/ folder
6. Document phase completion
7. Get approval before next phase

---

## ⚠️ CRITICAL CONTROLS

### **NEVER DO**
- Create multiple main project files
- Skip phase gate reviews
- Add features before current phase complete
- Proceed with failing tests or errors
- **Skip Git commits** before major changes

### **IMMEDIATE STOP CONDITIONS**
- Application fails to launch
- Performance degradation occurs
- Multiple project files created
- Phase requirements not met
- **Git working tree becomes messy** (too many uncommitted changes)

### **Emergency Protocol**
1. STOP all development
2. **Check Git status**: `git status`
3. **Rollback options**: `git log --oneline` to see commit history
4. **Revert if needed**: `git reset --hard [commit-hash]` or `git checkout [tag]`
5. Fix issues before continuing
6. Complete testing before proceeding
7. **Commit fixes**: `git add . && git commit -m "Fix: [description]"`

---

## 📊 SESSION MANAGEMENT

### **Start Each Session**
- [ ] Clear session goal defined
- [ ] Time limit set (max 3 hours)
- [ ] **Git status clean**: `git status` shows clean working tree
- [ ] **Pre-session commit**: `git commit -m "Session start: [goal]"`
- [ ] Status documented

### **End Each Session**
- [ ] Functionality tested
- [ ] **Git commit progress**: `git add . && git commit -m "Session end: [accomplished]"`
- [ ] Working version saved to /versions/ folder
- [ ] Progress documented
- [ ] Next session planned

---

**COMMITMENT**: Follow these rules without exceptions!