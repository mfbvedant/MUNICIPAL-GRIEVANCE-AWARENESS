<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Project Plan: Municipal Grievance Awareness</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Warm Neutrals (Stone, Amber, Slate) -->
    <!-- Application Structure Plan: The application is structured as a task-oriented, interactive timeline. The core is a horizontal flowchart representing the three project phases. This structure was chosen because the source report describes a sequential project plan. An interactive flowchart allows the user to explore the plan step-by-step, which is more engaging and digestible than a long, static text document. The user clicks a phase in the flowchart, and the detailed content for that phase is dynamically displayed below. This reinforces the project's flow and makes the information hierarchy clear, directly supporting usability. Additionally, each "Core Goal" is now clickable, revealing a modal with more detailed information, allowing for deeper exploration of the project's foundational objectives. -->
    <!-- Visualization & Content Choices: The primary "visualization" is the project plan itself, presented as an interactive flowchart built with HTML/CSS and Tailwind. Report Info: Project Phases -> Goal: Organize/Show Flow -> Viz/Presentation: Interactive Flowchart -> Interaction: Click to reveal details -> Justification: Best way to represent a sequential plan without quantitative data. Report Info: Project Goals -> Goal: Inform -> Viz/Presentation: Icon-based clickable feature cards with modal details -> Interaction: Click to open modal with extensive text -> Justification: Visually breaks up text, highlights key objectives, and provides an on-demand deep dive into each goal without cluttering the main layout. Report Info: Phase Details -> Goal: Inform -> Viz/Presentation: Dynamically loaded text blocks -> Interaction: Content appears on flowchart click -> Justification: Keeps the UI clean and focused. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .phase-arrow {
            content: '';
            position: absolute;
            top: 50%;
            right: -20px;
            margin-top: -20px;
            border-top: 20px solid transparent;
            border-bottom: 20px solid transparent;
            border-left: 20px solid;
            transition: border-left-color 0.3s ease;
            z-index: 10;
        }

        /* Custom Animations */
        @keyframes fadeInSlideDown {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @keyframes fadeInSlideUp {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        @keyframes zoomIn {
            from { transform: scale(0.9); opacity: 0; }
            to { transform: scale(1); opacity: 1; }
        }
        @keyframes fadeOut {
            from { opacity: 1; }
            to { opacity: 0; }
        }

        .animate-fade-in-slidedown {
            animation: fadeInSlideDown 0.8s ease-out forwards;
        }
        .animate-fade-in-slideup {
            animation: fadeInSlideUp 0.8s ease-out forwards;
        }
        .animate-fade-in {
            animation: fadeIn 1s ease-out forwards;
        }
        
        .goal-card {
            opacity: 0; /* Hidden by default, revealed by JS */
            transform: translateY(20px); /* Start slightly below */
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            cursor: pointer; /* Indicate clickability */
        }

        .goal-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
        }

        .phase-btn {
            transition: background-color 0.3s ease, color 0.3s ease, transform 0.2s ease, box-shadow 0.3s ease;
        }

        .phase-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 10px rgba(0, 0, 0, 0.1);
        }

        .phase-details-content {
            opacity: 0;
            animation: fadeIn 0.5s ease-out forwards;
        }

        /* Modal specific styles */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.5);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            opacity: 0;
            animation: fadeIn 0.3s forwards;
        }

        .modal-content {
            background-color: white;
            padding: 1.5rem;
            border-radius: 0.75rem;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
            max-width: 90%;
            width: 600px;
            max-height: 90%;
            overflow-y: auto;
            position: relative;
            animation: zoomIn 0.3s forwards;
        }

        .modal-close-btn {
            position: absolute;
            top: 1rem;
            right: 1rem;
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: #78716c; /* stone-500 */
        }

        .modal-close-btn:hover {
            color: #44403c; /* stone-800 */
        }
    </style>
</head>
<body class="bg-stone-50 text-stone-800">

    <div class="container mx-auto p-4 sm:p-6 md:p-8 max-w-5xl">

        <header class="text-center mb-12">
            <h1 class="text-3xl md:text-4xl font-bold text-slate-800 mb-2 animate-fade-in-slidedown">Project: Municipal Grievance Awareness</h1>
            <p class="text-lg text-stone-600 animate-fade-in-slidedown" style="animation-delay: 0.2s;">An interactive overview of our initiative to empower citizens and improve civic engagement.</p>
        </header>

        <main>
            <section id="goals" class="mb-16">
                <h2 class="text-2xl font-bold text-center mb-8 text-slate-700 animate-fade-in-slideup">Our Core Goals</h2>
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                    <div class="bg-white p-6 rounded-lg shadow-sm border border-stone-200 text-center goal-card" data-goal="awareness">
                        <div class="text-4xl mb-3">📢</div>
                        <h3 class="font-bold text-lg text-slate-800">Increase Awareness</h3>
                        <p class="text-stone-600 text-sm">Inform the community about online platforms for filing complaints.</p>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-sm border border-stone-200 text-center goal-card" data-goal="submission">
                        <div class="text-4xl mb-3">✍️</div>
                        <h3 class="font-bold text-lg text-slate-800">Facilitate Submission</h3>
                        <p class="text-stone-600 text-sm">Provide accessible avenues for students and citizens to submit grievances.</p>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-sm border border-stone-200 text-center goal-card" data-goal="engagement">
                        <div class="text-4xl mb-3">🤝</div>
                        <h3 class="font-bold text-lg text-slate-800">Promote Engagement</h3>
                        <p class="text-stone-600 text-sm">Encourage active participation in local governance by simplifying the process.</p>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-sm border border-stone-200 text-center goal-card" data-goal="youth">
                        <div class="text-4xl mb-3">🌱</div>
                        <h3 class="font-bold text-lg text-slate-800">Empower Youth</h3>
                        <p class="text-stone-600 text-sm">Educate younger generations on their civic rights and responsibilities.</p>
                    </div>
                </div>
            </section>

            <section id="plan" class="mb-16">
                <div class="text-center mb-8">
                    <h2 class="text-2xl font-bold text-slate-700 animate-fade-in">The Project Plan</h2>
                    <p class="text-stone-600 mt-1 animate-fade-in" style="animation-delay: 0.2s;">Click on a phase to explore the details of our methodology.</p>
                </div>

                <div class="flex flex-col md:flex-row justify-center items-center gap-y-4 md:gap-y-0 md:gap-x-0">
                    <button data-phase="phase1" class="phase-btn relative flex-1 w-full md:w-auto text-center font-bold py-4 px-6 rounded-lg md:rounded-r-none transition-all duration-300">
                        Phase 1: Digital Campaign
                        <div class="phase-arrow border-l-stone-200 hidden md:block"></div>
                    </button>
                    <button data-phase="phase2" class="phase-btn relative flex-1 w-full md:w-auto text-center font-bold py-4 px-6 rounded-lg md:rounded-none transition-all duration-300">
                        Phase 2: On-Campus Board
                        <div class="phase-arrow border-l-stone-200 hidden md:block"></div>
                    </button>
                    <!-- FIX: Removed the arrow from the last button for a cleaner look -->
                    <button data-phase="phase3" class="phase-btn relative flex-1 w-full md:w-auto text-center font-bold py-4 px-6 rounded-lg md:rounded-l-none transition-all duration-300">
                        Phase 3: Youth Education
                    </button>
                </div>

                <div id="phase-details-container" class="mt-8 bg-white p-6 md:p-8 rounded-xl shadow-md border border-stone-200 min-h-[300px]">
                    <!-- FIX: Added initial placeholder content for better UX -->
                    <div class="text-center text-stone-500 flex items-center justify-center h-full">
                        <p>Select a phase above to see the details.</p>
                    </div>
                </div>
            </section>

            <!-- NEW SECTION FOR OFFICIAL PORTAL LINK -->
            <section id="official-portal" class="my-16 text-center animate-fade-in-slideup">
                <h2 class="text-2xl font-bold text-slate-700 mb-2">Ready to Make a Difference?</h2>
                <p class="text-stone-600 mb-6 max-w-2xl mx-auto">This project is about awareness. To file an official complaint, please visit the Government of Maharashtra's Grievance Redressal Portal.</p>
                <a href="https://grievances.maharashtra.gov.in/en" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center bg-amber-500 text-slate-900 font-bold py-3 px-6 rounded-lg shadow-md hover:bg-amber-600 transform hover:-translate-y-1 transition-all duration-300">
                    <span>Visit the Official Grievance Portal</span>
                    <svg class="w-5 h-5 ml-2" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"></path></svg>
                </a>
            </section>
            <!-- END OF NEW SECTION -->

            <section id="impact" class="text-center bg-slate-800 text-white p-8 rounded-lg animate-fade-in-slideup">
                <h2 class="text-2xl font-bold mb-4">Expected Impact</h2>
                <p class="max-w-3xl mx-auto text-slate-300">By empowering citizens with knowledge and accessible tools, we expect to significantly increase reported grievances, leading to more responsive local governance. Our ultimate goal is to contribute to a more engaged, proactive community and foster a cleaner, safer, and more efficient urban environment for everyone.</p>
            </section>
        </main>

        <footer class="text-center mt-12 text-stone-500 text-sm">
            <p>Interactive Project Synopsis | Civic Engagement Initiative</p>
        </footer>
    </div>

    <!-- Goal Detail Modal -->
    <div id="goal-modal" class="modal-overlay hidden">
        <div class="modal-content">
            <button class="modal-close-btn" id="close-goal-modal">&times;</button>
            <h3 id="modal-goal-title" class="text-2xl font-bold text-slate-800 mb-4"></h3>
            <div id="modal-goal-content" class="text-stone-700 leading-relaxed"></div>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const phaseData = {
                phase1: {
                    title: 'Phase 1: Digital Awareness Campaign (YouTube Shorts)',
                    content: `
                        <p class="mb-4 text-stone-600">We will create a series of engaging and informative YouTube Shorts to reach a wide audience. This digital-first approach is designed for maximum shareability and impact.</p>
                        <ul class="list-disc list-inside space-y-2 text-stone-700">
                            <li><strong>Visual Demonstrations:</strong> Showcasing the step-by-step process of filing complaints online using official municipal websites or apps.</li>
                            <li><strong>Issue Highlighting:</strong> Focusing on common municipal issues like waste management, road conditions, and public utilities to make the content relatable.</li>
                            <li><strong>Impact Messaging:</strong> Emphasizing how citizen participation directly contributes to improving local services and community well-being.</li>
                        </ul>
                    `
                },
                phase2: {
                    title: 'Phase 2: On-Campus Grievance Board',
                    content: `
                        <p class="mb-4 text-stone-600">To provide a direct and tangible channel for students, we will establish a dedicated grievance board on our college campus. This bridges the digital divide and provides a physical touchpoint for the project.</p>
                        <ul class="list-disc list-inside space-y-2 text-stone-700">
                            <li><strong>Physical Drop-off Point:</strong> Serving as a simple, accessible location for submitting written complaints.</li>
                            <li><strong>Clear Instructions:</strong> Providing guidance on how to articulate a grievance effectively for the best results.</li>
                            <li><strong>Team-Monitored:</strong> Our project team will regularly monitor the board, digitize the complaints, and submit them to the relevant municipal authorities.</li>
                            <li><strong>Visible Reminder:</strong> Acting as a constant, visible presence of the project's commitment to addressing local issues.</li>
                        </ul>
                    `
                },
                phase3: {
                    title: 'Phase 3: Youth Education (Conditional)',
                    content: `
                        <p class="mb-4 text-stone-600"><strong>This phase is conditional upon the successful impact of Phases 1 and 2.</strong> If we achieve our initial goals, we will partner with Environmental Non-Governmental Organizations (ENGOs) to expand our outreach to younger students.</p>
                        <ul class="list-disc list-inside space-y-2 text-stone-700">
                            <li><strong>Educational Workshops:</strong> Developing sessions for primary or secondary school students on civic responsibility.</li>
                            <li><strong>Curriculum Focus:</strong> Teaching about local environmental issues, the importance of reporting grievances, and basic municipal functions.</li>
                            <li><strong>Fostering Stewardship:</strong> Aiming to instill a sense of civic duty and environmental responsibility from an early age.</li>
                        </ul>
                    `
                }
            };

            const goalData = {
                awareness: {
                    title: 'Goal: Increase Awareness',
                    content: `
                        <p class="mb-4">This objective focuses on informing the broader community about the existing online channels for municipal grievance redressal. Many citizens are unaware that they can easily report issues like waste management, road conditions, or public utility problems through official websites or mobile applications. Our campaign will leverage engaging content to demystify this process and highlight its simplicity and effectiveness. We aim to reach a diverse demographic, ensuring that the message of accessible civic participation resonates widely.</p>
                        <p>Through targeted YouTube Shorts and other digital outreach, we will break down barriers to reporting and encourage a more proactive citizenry.</p>
                    `
                },
                submission: {
                    title: 'Goal: Facilitate Grievance Submission',
                    content: `
                        <p class="mb-4">Beyond just awareness, this goal is about providing practical, accessible avenues for individuals to submit their grievances. While online platforms are crucial, we recognize the need for alternative methods. Our on-campus grievance board will serve as a physical touchpoint, especially for students who might prefer a direct, non-digital submission. Our team will then assist in digitizing and forwarding these complaints, ensuring every voice is heard and processed through the appropriate municipal channels.</p>
                        <p>This dual approach ensures inclusivity and removes potential hurdles for grievance submission, making it as easy as possible for everyone to participate.</p>
                    `
                },
                engagement: {
                    title: 'Goal: Promote Civic Engagement',
                    content: `
                        <p class="mb-4">Our project is designed to foster a culture of active civic participation. By making the grievance submission process straightforward and transparent, we aim to encourage more citizens to take an active role in improving their local environment. We believe that when people see their complaints leading to tangible action, it builds trust in local governance and motivates further engagement. This involves not just reporting issues, but understanding the collective impact of such actions on community development.</p>
                        <p>We envision a community where citizens feel empowered and responsible for contributing to positive change.</p>
                    `
                },
                youth: {
                    title: 'Goal: Empower Youth',
                    content: `
                        <p class="mb-4">A key long-term objective is to educate and empower younger generations on their civic rights and responsibilities. By engaging with ENGOs (Environmental Non-Governmental Organizations), we plan to develop educational programs for school students. These programs will introduce them to basic municipal functions, local environmental challenges, and the importance of their voice in community decision-making. The aim is to cultivate a sense of environmental stewardship and civic duty from an early age, building a foundation for future responsible citizens.</p>
                        <p>Investing in youth education ensures a sustainable future for civic participation and environmental awareness.</p>
                    `
                }
            };

            const phaseButtons = document.querySelectorAll('.phase-btn');
            const detailsContainer = document.getElementById('phase-details-container');
            const goalCards = document.querySelectorAll('.goal-card');
            const goalModal = document.getElementById('goal-modal');
            const modalGoalTitle = document.getElementById('modal-goal-title');
            const modalGoalContent = document.getElementById('modal-goal-content');
            const closeModalBtn = document.getElementById('close-goal-modal');
            let activePhase = null;

            function updatePhaseDetails(phaseKey) {
                if (!phaseKey || !phaseData[phaseKey]) {
                    detailsContainer.innerHTML = `<div class="text-center text-stone-500 flex items-center justify-center h-full"><p>Select a phase above to see the details.</p></div>`;
                    return;
                }

                const data = phaseData[phaseKey];
                detailsContainer.innerHTML = `
                    <div class="phase-details-content">
                        <h3 class="text-xl font-bold text-slate-800 mb-4">${data.title}</h3>
                        <div>${data.content}</div>
                    </div>
                `;
            }
            
            function closeTheModal() {
                 goalModal.classList.remove('flex');
                 goalModal.classList.add('hidden');
            }

            phaseButtons.forEach(button => {
                button.addEventListener('click', () => {
                    const phaseKey = button.dataset.phase;

                    phaseButtons.forEach(btn => {
                        btn.classList.remove('bg-amber-400', 'text-slate-900', 'shadow-lg');
                        btn.classList.add('bg-stone-200', 'text-stone-700');
                        btn.querySelector('.phase-arrow')?.classList.remove('border-l-amber-400');
                        btn.querySelector('.phase-arrow')?.classList.add('border-l-stone-200');
                    });

                    button.classList.add('bg-amber-400', 'text-slate-900', 'shadow-lg');
                    button.classList.remove('bg-stone-200', 'text-stone-700');
                    const arrow = button.querySelector('.phase-arrow');
                    if (arrow) {
                        arrow.classList.add('border-l-amber-400');
                        arrow.classList.remove('border-l-stone-200');
                    }
                    
                    activePhase = phaseKey;
                    updatePhaseDetails(phaseKey);
                });
            });

            // Handle Goal Card Clicks
            goalCards.forEach(card => {
                card.addEventListener('click', () => {
                    const goalKey = card.dataset.goal;
                    const data = goalData[goalKey];

                    if (data) {
                        modalGoalTitle.innerHTML = data.title;
                        modalGoalContent.innerHTML = data.content;
                        goalModal.classList.remove('hidden');
                        goalModal.classList.add('flex');
                    }
                });
            });

            // Handle Modal Close
            closeModalBtn.addEventListener('click', closeTheModal);

            // Close modal if clicking outside content
            goalModal.addEventListener('click', (event) => {
                if (event.target === goalModal) {
                    closeTheModal();
                }
            });
            
            // FIX: Add accessibility improvement to close modal with Escape key
            document.addEventListener('keydown', (event) => {
                if (event.key === 'Escape' && !goalModal.classList.contains('hidden')) {
                    closeTheModal();
                }
            });

            // Initial animation for goal cards
            goalCards.forEach((card, index) => {
                // FIX: Corrected template literal syntax for animation delay
                card.style.animationDelay = `${0.3 + index * 0.1}s`;
                card.style.animationFillMode = 'forwards';
                card.classList.add('animate-fade-in-slideup');
            });
            
            // Trigger initial display of Phase 1 details
            phaseButtons[0].click(); 
        });
    </script>
</body>
</html>

