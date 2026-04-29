#!/bin/bash

# Jordan Martin Lopez - Portfolio & Resume Script
# Purpose: Apply for NSF CISE REU 2026 (AI & Cybersecurity)

# --- SYSTEM VARIABLES ---
NAME="Jordan Martin Lopez"
EMAIL="cristobairl.irl@gmail.com"
MAJOR="Computer Science, University of South Florida"
GPA="3.36"
GRADUATION="Dec 2027"

# --- COLORS FOR READABILITY ---
GREEN='\033[0;32m'
CYAN='\033[0;36m'
NC='\033[0m' # No Color

echo -e "${CYAN}Initializing Candidate Profile...${NC}"
sleep 1

# --- EDUCATION & ETHOS ---
echo -e "\n${GREEN}[ EDUCATION ]${NC}"
echo "Institution: $MAJOR"
echo "Current GPA: $GPA"
echo "Background: Latino in CS (Strongly motivated for diversity in research)"

# --- FEATURED PROJECT: PRINT LEDGER ASSISTANT (PLA) ---
echo -e "\n${GREEN}[ FEATURED_PROJECT: Print Ledger Assistant ]${NC}"
echo "Status: Active Deployment (USF 3D Print Lab)"
echo "Stack: React, Node.js, Supabase, FlashForge TCP API"
echo "Cybersecurity Features:"
echo "  - Magnetic Card Authentication (Access Control)"
echo "  - TCP Watchdog ('Snipe'): Terminating unauthorized print activity"
echo "  - Real-time Telemetry: Monitoring hardware status via Port 8899"

# --- AI & HARDWARE EXPERIENCE ---
echo -e "\n${GREEN}[ OTHER_PROJECTS ]${NC}"
echo "1. HelloO-Plate (HackUSF AI Assistant):"
echo "   - Integrated Gemini API for NLP and prompt engineering"
echo "2. Arduino Line-Following Vehicle:"
echo "   - Programmed logic in C++ with custom CAD-designed chassis"

# --- TECHNICAL TOOLKIT ---
echo -e "\n${GREEN}[ STACK_CHECK ]${NC}"
echo "Languages: C, C++, Python, TypeScript, JavaScript, HTML, CSS"
echo "Tools: Git, GitHub, VS Code, Fusion 360, Arduino IDE"
echo "Security Interests: Secure/Trustworthy AI, Hardware Security, Adversarial AI"

# --- CONTACT ---
echo -e "\n${CYAN}Profile Complete. Ready for REU 2026 Interview.${NC}"
echo "Contact: $EMAIL"
echo "GitHub: https://github.com/cristobairl"
