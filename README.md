<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BCI Campus Farewell Invitation</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        body {
            background: linear-gradient(rgba(34, 87, 122, 0.85), rgba(56, 163, 165, 0.8)), 
                        url('http://www.newswire.lk/wp-content/uploads/2020/10/DJI_0142.jpg');
            background-size: cover; background-position: center; color: white; min-height: 100vh;
            display: flex; justify-content: center; align-items: center; padding: 20px;
        }
        .container { max-width: 800px; width: 100%; margin: 0 auto; position: relative; }
        .step { display: none; background: rgba(255, 255, 255, 0.15); backdrop-filter: blur(10px);
            border-radius: 20px; padding: 40px; width: 100%; box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
            text-align: center; border: 1px solid rgba(255, 255, 255, 0.2); }
        .active { display: block; }
        .campus-header { margin-bottom: 30px; }
        .campus-header h1 { font-size: 2.8rem; margin-bottom: 10px; text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3); color: #e0f7fa; }
        .campus-header p { font-size: 1.2rem; opacity: 0.9; color: #b2ebf2; }
        .invitation-content { margin: 30px 0; padding: 20px; background: rgba(255, 255, 255, 0.15);
            border-radius: 15px; border: 1px solid rgba(255, 255, 255, 0.1); }
        .invitation-content h2 { font-size: 2rem; margin-bottom: 20px; color: #a5d6a7; }
        .details { text-align: left; margin: 25px 0; }
        .detail-item { display: flex; margin-bottom: 15px; align-items: center; }
        .detail-icon { width: 40px; height: 40px; background: rgba(255, 255, 255, 0.2); border-radius: 50%;
            display: flex; justify-content: center; align-items: center; margin-right: 15px; font-size: 1.2rem; }
        .message { font-style: italic; margin: 25px 0; line-height: 1.6; padding: 15px;
            border-left: 3px solid #4db6ac; background: rgba(0, 0, 0, 0.1); border-radius: 0 10px 10px 0; }
        .teacher-name { font-size: 1.5rem; color: #a5d6a7; margin: 15px 0; padding: 10px;
            background: rgba(0, 0, 0, 0.2); border-radius: 10px; font-weight: bold; }
        .action-buttons { display: flex; justify-content: center; gap: 20px; margin-top: 30px; }
        .btn { padding: 15px 40px; font-size: 1.1rem; border-radius: 50px; cursor: pointer;
            transition: transform 0.3s, box-shadow 0.3s; box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
            border: none; font-weight: bold; }
        .accept-btn { background: linear-gradient(to right, #4CAF50, #2E7D32); color: white; }
        .reject-btn { background: linear-gradient(to right, #f44336, #c62828); color: white; }
        .admin-btn { background: linear-gradient(to right, #FF9800, #F57C00); color: white; padding: 10px 20px; font-size: 0.9rem; }
        .clear-btn { background: linear-gradient(to right, #ff0000, #cc0000); color: white; padding: 10px 20px; font-size: 0.9rem; }
        .btn:hover { transform: translateY(-3px); box-shadow: 0 8px 20px rgba(0, 0, 0, 0.4); }
        .footer { margin-top: 30px; font-size: 0.9rem; opacity: 0.8; }
        .confetti { position: fixed; width: 10px; height: 10px; background-color: #4db6ac; opacity: 0.7;
            border-radius: 50%; z-index: -1; }
        .name-input { width: 100%; padding: 15px; font-size: 1.2rem; border-radius: 10px; border: none;
            margin: 20px 0; text-align: center; background: rgba(255, 255, 255, 0.9); color: #00695c; }
        .submit-btn { background: linear-gradient(to right, #00796b, #004d40); color: white;
            padding: 15px 40px; font-size: 1.1rem; border-radius: 50px; cursor: pointer; border: none;
            transition: transform 0.3s, box-shadow 0.3s; box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3); }
        .submit-btn:hover { transform: translateY(-3px); box-shadow: 0 8px 20px rgba(0, 0, 0, 0.4); }
        .campus-logo { font-size: 3rem; margin-bottom: 15px; color: #4db6ac; }
        .nature-decoration { position: absolute; width: 100px; height: 100px; opacity: 0.3; z-index: -1; }
        .leaf-1 { top: 10%; left: 5%; transform: rotate(45deg); color: #a5d6a7; font-size: 80px; }
        .leaf-2 { bottom: 10%; right: 5%; transform: rotate(-20deg); color: #4db6ac; font-size: 100px; }
        .success-message { 
            background: rgba(76, 182, 172, 0.3); 
            padding: 15px; 
            border-radius: 10px; 
            margin: 20px 0;
            border-left: 4px solid #4db6ac;
        }
        .admin-panel { 
            background: rgba(0, 0, 0, 0.3); 
            padding: 20px; 
            border-radius: 10px; 
            margin: 20px 0;
            text-align: left;
        }
        .response-item { 
            background: rgba(255, 255, 255, 0.1); 
            padding: 15px; 
            margin: 10px 0; 
            border-radius: 8px;
            border-left: 5px solid #4db6ac;
        }
        .response-accepted { border-left-color: #4CAF50; }
        .response-declined { border-left-color: #f44336; }
        .admin-access-btn {
            position: fixed;
            top: 20px;
            right: 20px;
            background: rgba(255, 152, 0, 0.9);
            color: white;
            border: none;
            padding: 10px 15px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 0.8rem;
            z-index: 1000;
            backdrop-filter: blur(10px);
            box-shadow: 0 4px 12px rgba(0,0,0,0.3);
        }
        .admin-access-btn:hover {
            background: rgba(255, 152, 0, 1);
            transform: translateY(-2px);
        }
        .stats { 
            display: flex; 
            justify-content: space-around; 
            margin: 20px 0;
        }
        .stat-box { 
            background: rgba(255,255,255,0.1); 
            padding: 15px; 
            border-radius: 10px; 
            flex: 1; 
            margin: 0 10px;
        }
        @media (max-width: 600px) {
            .step { padding: 25px; }
            .campus-header h1 { font-size: 2rem; }
            .invitation-content h2 { font-size: 1.7rem; }
            .action-buttons { flex-direction: column; }
            .nature-decoration { display: none; }
            .stats { flex-direction: column; }
            .stat-box { margin: 5px 0; }
            .admin-access-btn {
                top: 10px;
                right: 10px;
                padding: 8px 12px;
                font-size: 0.7rem;
            }
        }
    </style>
</head>
<body>
    <div class="nature-decoration leaf-1">🌿</div>
    <div class="nature-decoration leaf-2">🍃</div>
    
    <!-- FIXED ADMIN BUTTON - ALWAYS VISIBLE -->
    <button class="admin-access-btn" onclick="showAdminLogin()">
        🔧 Admin Panel
    </button>
    
    <div class="container">
        <!-- Step 1: Name Entry -->
        <div id="step1" class="step active">
            <div class="campus-header">
                <div class="campus-logo">🏛️</div>
                <h1>BCI Campus</h1>
                <p>Celebrating the end of an unforgettable chapter</p>
            </div>
            <div class="invitation-content">
                <h2>Welcome Respected Teacher!</h2>
                <p>Please enter your name to view your special invitation:</p>
                <input type="text" id="teacherName" class="name-input" placeholder="Enter your full name">
                <button id="submitName" class="submit-btn">View Invitation</button>
            </div>
        </div>
        
        <!-- Step 2: Invitation Card (ACCEPT/REJECT PAGE) -->
        <div id="step2" class="step">
            <div class="campus-header">
                <div class="campus-logo">🏛️</div>
                <h1>BCI Campus</h1>
                <p>Celebrating the end of an unforgettable chapter</p>
            </div>
            <div class="invitation-content">
                <h2>You're Invited!</h2>
                <div class="teacher-name" id="displayName">Teacher Name</div>
                <div class="message">
                    As our campus days at BCI come to a close, we would be honored to have you join us 
                    for a special farewell celebration. Your guidance has been invaluable throughout 
                    our journey, and we'd love to share this final campus memory with you.
                </div>
                <div class="details">
                    <div class="detail-item"><div class="detail-icon">📅</div><div><strong>Date:</strong> December 3rd, 2025</div></div>
                    <div class="detail-item"><div class="detail-icon">⏰</div><div><strong>Time:</strong> 9:30 AM onwards</div></div>
                    <div class="detail-item"><div class="detail-icon">📍</div><div><strong>Venue:</strong> Classroom JHN 03</div></div>
                </div>
                <div class="action-buttons">
                    <button id="acceptBtn" class="btn accept-btn">Accept with Pleasure</button>
                    <button id="rejectBtn" class="btn reject-btn">Regretfully Decline</button>
                </div>
            </div>
        </div>
        
        <!-- Step 3: Thank You Page -->
        <div id="step3" class="step">
            <div class="campus-header">
                <div class="campus-logo">🏛️</div>
                <h1>BCI Campus</h1>
                <p>Thank You for Your Response!</p>
            </div>
            <div class="invitation-content">
                <h2 id="responseMessage">Response Message</h2>
                
                <div class="message" id="personalMessage">
                    Personal message will appear here
                </div>
                
                <div class="success-message" id="successMessage">
                    Your response has been recorded. We look forward to celebrating with you!
                </div>
                
                <div class="footer">
                    <p>Thank you for being part of our BCI Campus journey!</p>
                    <p>- The Final A, BCI Campus </p>
                </div>
            </div>
        </div>
        
        <!-- Step 4: Admin Login -->
        <div id="step4" class="step">
            <div class="campus-header">
                <div class="campus-logo">🏛️</div>
                <h1>BCI Campus - Admin</h1>
                <p>Organizer Access Panel</p>
            </div>
            <div class="invitation-content">
                <h2>Admin Login</h2>
                <p style="margin-bottom: 20px; opacity: 0.8;">Enter password to view response summary</p>
                <input type="password" id="adminPassword" class="name-input" placeholder="Enter admin password">
                <button onclick="checkAdminPassword()" class="submit-btn">Login</button>
                <p style="margin-top: 15px; font-size: 0.9em; opacity: 0.7;">Hint: The password is "BCI2025"</p>
                <button onclick="goBackToHome()" class="admin-btn" style="margin-top: 20px;">Back to Invitation</button>
            </div>
        </div>
        
        <!-- Step 5: Admin Panel -->
        <div id="step5" class="step">
            <div class="campus-header">
                <div class="campus-logo">🏛️</div>
                <h1>BCI Campus - Response Summary</h1>
                <p>Teacher Invitation Status</p>
            </div>
            <div class="invitation-content">
                <div class="stats">
                    <div class="stat-box">
                        <h3>Total Responses</h3>
                        <p id="totalCount" style="font-size: 2rem; margin: 10px 0;">0</p>
                    </div>
                    <div class="stat-box">
                        <h3>Accepted</h3>
                        <p id="acceptedCount" style="font-size: 2rem; margin: 10px 0; color: #4CAF50;">0</p>
                    </div>
                    <div class="stat-box">
                        <h3>Declined</h3>
                        <p id="declinedCount" style="font-size: 2rem; margin: 10px 0; color: #f44336;">0</p>
                    </div>
                </div>
                
                <div class="admin-panel">
                    <h3>All Responses</h3>
                    <div id="responseList">
                        <p>No responses yet.</p>
                    </div>
                </div>
                
                <div class="action-buttons">
                    <button onclick="downloadResponses()" class="btn admin-btn">Download as CSV</button>
                    <button onclick="clearAllResponses()" class="btn clear-btn">Clear All Responses</button>
                    <button onclick="goBackToHome()" class="btn admin-btn">Back to Invitation</button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Simple storage - responses will be saved in your browser's localStorage
        let teacherResponses = JSON.parse(localStorage.getItem('bciTeacherResponses')) || [];
        
        // DOM Elements
        const step1 = document.getElementById('step1');
        const step2 = document.getElementById('step2');
        const step3 = document.getElementById('step3');
        const step4 = document.getElementById('step4');
        const step5 = document.getElementById('step5');
        const teacherNameInput = document.getElementById('teacherName');
        const submitNameBtn = document.getElementById('submitName');
        const displayName = document.getElementById('displayName');
        const acceptBtn = document.getElementById('acceptBtn');
        const rejectBtn = document.getElementById('rejectBtn');
        const responseMessage = document.getElementById('responseMessage');
        const personalMessage = document.getElementById('personalMessage');
        const successMessage = document.getElementById('successMessage');
        const adminPassword = document.getElementById('adminPassword');
        const responseList = document.getElementById('responseList');
        const totalCount = document.getElementById('totalCount');
        const acceptedCount = document.getElementById('acceptedCount');
        const declinedCount = document.getElementById('declinedCount');
        
        // Current teacher data
        let currentTeacher = { name: '', response: '' };
        
        // Event Listeners
        submitNameBtn.addEventListener('click', proceedToInvitation);
        acceptBtn.addEventListener('click', () => handleResponse('accepted'));
        rejectBtn.addEventListener('click', () => handleResponse('declined'));
        
        // Admin password - you can change this
        const ADMIN_PASSWORD = "BCI2025";
        
        // Functions
        function proceedToInvitation() {
            const name = teacherNameInput.value.trim();
            if (name === '') { 
                alert('Please enter your name'); 
                return; 
            }
            
            currentTeacher.name = name;
            displayName.textContent = name;
            
            // Always show the invitation page (Step 2) first
            step1.classList.remove('active');
            step2.classList.add('active');
            createConfetti();
        }
        
        function handleResponse(response) {
            currentTeacher.response = response;
            
            // Add or update response
            const existingIndex = teacherResponses.findIndex(t => t.name.toLowerCase() === currentTeacher.name.toLowerCase());
            if (existingIndex !== -1) {
                teacherResponses[existingIndex].response = response;
                teacherResponses[existingIndex].timestamp = new Date().toLocaleString();
            } else {
                teacherResponses.push({
                    name: currentTeacher.name,
                    response: response,
                    timestamp: new Date().toLocaleString()
                });
            }
            
            // Save to localStorage
            localStorage.setItem('bciTeacherResponses', JSON.stringify(teacherResponses));
            
            showThankYouPage();
        }
        
        function showThankYouPage() {
            step2.classList.remove('active');
            step3.classList.add('active');
            
            if (currentTeacher.response === 'accepted') {
                responseMessage.textContent = 'Thank You for Accepting!';
                personalMessage.innerHTML = `
                    Dear ${currentTeacher.name},<br><br>
                    We're thrilled that you'll be joining us for our farewell celebration at BCI Campus! 
                    Your presence means so much to all of us. We look forward to creating 
                    one last beautiful campus memory with you.
                `;
                successMessage.style.display = 'block';
                createConfetti();
            } else {
                responseMessage.textContent = 'We Understand';
                personalMessage.innerHTML = `
                    Dear ${currentTeacher.name},<br><br>
                    We're saddened that you won't be able to join us, but we completely understand. 
                    Thank you for everything you've done for us during our time at BCI Campus.
                `;
                successMessage.style.display = 'none';
            }
        }
        
        // Admin Functions
        function showAdminLogin() {
            // Hide all steps
            step1.classList.remove('active');
            step2.classList.remove('active');
            step3.classList.remove('active');
            step5.classList.remove('active');
            
            // Show admin login
            step4.classList.add('active');
        }
        
        function checkAdminPassword() {
            if (adminPassword.value === ADMIN_PASSWORD) {
                step4.classList.remove('active');
                step5.classList.add('active');
                updateAdminPanel();
            } else {
                alert('Incorrect password. Please try again.');
                adminPassword.value = '';
                adminPassword.focus();
            }
        }
        
        function updateAdminPanel() {
            // Update statistics
            totalCount.textContent = teacherResponses.length;
            const accepted = teacherResponses.filter(r => r.response === 'accepted').length;
            const declined = teacherResponses.filter(r => r.response === 'declined').length;
            
            acceptedCount.textContent = accepted;
            declinedCount.textContent = declined;
            
            // Update response list
            if (teacherResponses.length === 0) {
                responseList.innerHTML = '<p>No responses yet.</p>';
                return;
            }
            
            let html = '';
            teacherResponses.forEach((response, index) => {
                const statusClass = response.response === 'accepted' ? 'response-accepted' : 'response-declined';
                const statusIcon = response.response === 'accepted' ? '✅' : '❌';
                
                html += `
                <div class="response-item ${statusClass}">
                    <strong>${index + 1}. ${response.name}</strong>
                    <div style="margin-top: 5px;">
                        <span>${statusIcon} ${response.response.toUpperCase()}</span>
                        <span style="float: right; font-size: 0.8rem; opacity: 0.7;">${response.timestamp}</span>
                    </div>
                </div>`;
            });
            
            responseList.innerHTML = html;
        }
        
        function downloadResponses() {
            if (teacherResponses.length === 0) {
                alert('No responses to download.');
                return;
            }
            
            let csv = 'Name,Response,Timestamp\n';
            teacherResponses.forEach(response => {
                csv += `"${response.name}","${response.response}","${response.timestamp}"\n`;
            });
            
            const blob = new Blob([csv], { type: 'text/csv' });
            const url = window.URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'bci_farewell_responses.csv';
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            window.URL.revokeObjectURL(url);
        }
        
        // NEW FUNCTION: Clear all responses
        function clearAllResponses() {
            if (confirm('⚠️ ARE YOU SURE?\n\nThis will permanently delete ALL teacher responses and cannot be undone!')) {
                if (confirm('🚨 FINAL WARNING!\n\nThis will erase all response data. Click OK to confirm deletion.')) {
                    teacherResponses = [];
                    localStorage.setItem('bciTeacherResponses', JSON.stringify(teacherResponses));
                    updateAdminPanel();
                    alert('All responses have been cleared successfully!');
                }
            }
        }
        
        function goBackToHome() {
            // Go back to the first step
            step4.classList.remove('active');
            step5.classList.remove('active');
            step1.classList.add('active');
            
            // Clear the admin password field
            adminPassword.value = '';
        }
        
        // Confetti effect
        function createConfetti() {
            const colors = ['#4db6ac', '#a5d6a7', '#80deea', '#b2ebf2', '#c8e6c9'];
            for (let i = 0; i < 100; i++) {
                const confetti = document.createElement('div');
                confetti.className = 'confetti';
                confetti.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                confetti.style.left = Math.random() * 100 + 'vw';
                confetti.style.top = Math.random() * 100 + 'vh';
                confetti.style.transform = `scale(${Math.random()})`;
                confetti.style.width = Math.random() * 10 + 5 + 'px';
                confetti.style.height = Math.random() * 10 + 5 + 'px';
                document.body.appendChild(confetti);
                const animation = confetti.animate([
                    { transform: 'translateY(0vh) rotate(0deg)', opacity: 1 },
                    { transform: `translateY(${Math.random() * 100 + 50}vh) rotate(${Math.random() * 360}deg)`, opacity: 0 }
                ], { duration: Math.random() * 3000 + 2000, easing: 'cubic-bezier(0.215, 0.61, 0.355, 1)' });
                animation.onfinish = () => { confetti.remove(); };
            }
        }
        
        // Allow Enter key to submit name
        teacherNameInput.addEventListener('keypress', function(e) {
            if (e.key === 'Enter') { proceedToInvitation(); }
        });
        
        // Allow Enter key in admin password
        adminPassword.addEventListener('keypress', function(e) {
            if (e.key === 'Enter') { checkAdminPassword(); }
        });
        
        // Keep the hidden key press as backup
        let adminKeyCount = 0;
        document.addEventListener('keydown', function(e) {
            if (e.key === 'a' || e.key === 'A') {
                adminKeyCount++;
                if (adminKeyCount === 3) {
                    showAdminLogin();
                    adminKeyCount = 0;
                }
                
                // Reset counter after 2 seconds
                setTimeout(() => { adminKeyCount = 0; }, 2000);
            }
        });
    </script>
</body>
</html>
