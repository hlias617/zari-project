[ticket.html](https://github.com/user-attachments/files/23260259/ticket.html)
<!DOCTYPE html>
<html lang="el">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zari | Ticket Management</title>
    
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">

    <style>
       
        *, *::before, *::after {
            box-sizing: border-box; 
        }
        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            margin: 0;
            background-color: #f4f7fa; 
            color: #172b4d; 
            line-height: 1.5;
            min-height: 100vh;
        }

        
        .icon {
            width: 16px;
            height: 16px;
            stroke-width: 2;
            vertical-align: middle;
            fill: none;
        }
        
        
        #zari-logo {
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 24px;
            font-family: 'Inter', sans-serif;
            font-size: 2rem; 
            font-weight: 700;
            color: #091e42; 
            line-height: 1;
        }
        #zari-logo svg {
            width: 32px;
            height: 32px;
            margin-right: 10px;
            color: #0052cc; 
            stroke-width: 2;
        }

        
        #login-screen {
            display: flex; 
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            padding: 20px;
        }
        .login-box {
            width: 100%;
            max-width: 380px;
            padding: 32px;
            background: #ffffff;
            border-radius: 8px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
            border-top: 4px solid #0052cc; 
        }
        .login-box h2 {
            display: none; 
        }
        .input-group { margin-bottom: 16px; }
        .input-group label { display: block; margin-bottom: 6px; font-weight: 500; font-size: 0.9rem; color: #5e6c84; }
        .input-group input { 
            width: 100%; padding: 10px 12px; 
            border: 1px solid #dfe1e6; 
            border-radius: 4px; background-color: #fafbfc; font-family: 'Inter', sans-serif; font-size: 1rem; transition: all 0.2s ease; 
        }
        .input-group input:focus { 
            background-color: #fff; 
            border-color: #0052cc; 
            box-shadow: 0 0 0 1px #0052cc; 
            outline: none; 
        }
        #login-button { 
            width: 100%; padding: 12px; margin-top: 8px; font-size: 1rem; font-weight: 600; color: white; 
            background-color: #0052cc; 
            border: none; border-radius: 5px; cursor: pointer; transition: all 0.2s ease-in-out; 
            box-shadow: 0 2px 4px rgba(0, 82, 204, 0.2); 
        }
        #login-button:hover { 
            background-color: #0041a3; 
            box-shadow: 0 4px 8px rgba(0, 82, 204, 0.3);
            transform: translateY(-1px);
        }
        
       
        #main-app {
            display: none; 
        }
        .ticket-app-container {
            display: flex; 
            min-height: 100vh;
        }

       
        .ticket-board {
            flex: 3;
            padding: 24px;
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
            align-content: flex-start;
            gap: 20px;
            position: relative; 
        }

       
        #empty-board-message {
            position: absolute;
            top: 50px;
            left: 50%;
            transform: translateX(-50%);
            text-align: center;
            color: #97a0af;
            font-size: 1.1rem;
            font-weight: 500;
            display: none; 
        }
        #empty-board-message svg {
            display: block;
            margin: 0 auto 16px auto;
            width: 64px;
            height: 64px;
            color: #dfe1e6;
        }

       
        .options-sidebar {
            flex: 1;
            max-width: 300px;
            padding: 24px;
            background-color: #ffffff;
            border-left: 1px solid #dfe1e6;
            box-shadow: -5px 0 15px rgba(0,0,0,0.03);
            display: flex;
            flex-direction:column;
        }
        .options-sidebar h3 {
            margin-top: 0;
            font-weight: 600;
            font-size: 1.25rem;
            border-bottom: 1px solid #dfe1e6;
            padding-bottom: 10px;
            color: #091e42;
        }

        
        .user-profile {
            padding: 16px;
            margin-bottom: 16px;
            background: #f4f7fa;
            border: 1px solid #dfe1e6;
            border-radius: 5px;
            text-align: center;
        }
        .user-profile .welcome-text {
            font-size: 0.9rem;
            color: #5e6c84;
            display: block;
        }
        .user-profile #welcome-username {
           font-size: 1.1rem;
    font-weight: 600;
    color: #172b4d;

    
    display: block; 
    width: 100%;
    white-space: nowrap; 
    overflow: hidden; 
    text-overflow: ellipsis; 
        }

       
        .btn-with-icon {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px; 
            transition: all 0.2s ease-in-out;
        }
        .btn-with-icon .icon {
            transition: all 0.2s ease-in-out;
        }

      
        .ticket-box {
            height: 190px;
            background-color: #ffffff;
            border: 1px solid #dfe1e6;
            border-radius: 8px; 
            padding: 16px;
            box-shadow: 0 1px 3px rgba(23, 43, 77, 0.1), 0 1px 2px rgba(23, 43, 77, 0.08);
            display: flex;
            flex-direction: column;
            position: relative;
            transition: all 0.2s cubic-bezier(0.25, 0.8, 0.25, 1);
        }
        .ticket-box:hover {
            transform: translateY(-3px);
            box-shadow: 0 4px 12px rgba(23, 43, 77, 0.15), 0 2px 4px rgba(23, 43, 77, 0.1);
        }
        
        
        .status-badge {
            position: absolute;
            top: 12px;
            left: 16px;
            background-color: #E3FCEF; 
            color: #006644; 
            padding: 2px 8px;
            border-radius: 4px;
            font-size: 0.75rem;
            font-weight: 600;
            display: none; 
        }
        .ticket-box.saved .status-badge {
            display: block;
        }

        .ticket-box label { 
            font-size: 0.8rem; font-weight: 600; margin-bottom: 8px; color: #5e6c84; 
        }
        .ticket-box.saved label {
            display: none;
        }

        .ticket-box input[type="text"] { 
            width: 100%; padding: 8px 10px; 
            border: 1px solid #dfe1e6;
            border-radius: 4px; 
            background-color: #fafbfc;
            font-family: 'Inter', sans-serif; 
            font-size: 1rem; 
            font-weight: 500;
            color: #172b4d; 
            transition: all 0.2s ease; 
        }
        .ticket-box input[type="text"]:focus { 
            background-color: #fff; 
            border-color: #0052cc;
            box-shadow: 0 0 0 1px #0052cc; 
            outline: none; 
        }
        .ticket-box.saved input[type="text"] {
            background-color: #f4f7fa; 
            border-color: #dfe1e6;
            color: #5e6c84; 
            margin-top: 16px; 
        }
        
       
        .ticket-controls { 
            margin-top: auto; 
            padding-top: 12px; 
            display: flex; 
            gap: 8px; 
        }
        .ticket-save-btn, .ticket-edit-btn {
            flex: 1; 
            padding: 8px 12px; font-size: 0.9rem; font-weight: 600;
            border: none;
            border-radius: 4px; cursor: pointer;
        }
        .ticket-save-btn { 
            background-color: #0052cc; color: white; 
        }
        .ticket-save-btn:hover { background-color: #0041a3; }
        .ticket-edit-btn { 
            background-color: #f4f7fa; color: #42526e; 
            border: 1px solid #dfe1e6;
        }
        .ticket-edit-btn:hover { background-color: #dfe1e6; }

      
        .card-top-controls {
            position: absolute;
            top: 8px;
            right: 8px;
            display: flex;
            gap: 4px; 
        }

      
        .delete-ticket-btn, .archive-ticket-btn, .unarchive-ticket-btn {
            background: none; border: none;
            cursor: pointer; padding: 0; line-height: 1;
            width: 28px; height: 28px; border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            transition: all 0.2s ease;
        }
        .delete-ticket-btn .icon { color: #97a0af; stroke-width: 2.5; }
        .delete-ticket-btn:hover { background-color: #fbeae5; }
        .delete-ticket-btn:hover .icon { color: #de350b; }
        
        .archive-ticket-btn .icon { color: #97a0af; stroke-width: 2; }
        .archive-ticket-btn:hover { background-color: #e6f0ff; }
        .archive-ticket-btn:hover .icon { color: #0052cc; }

        .unarchive-ticket-btn { display: none; } 
        .unarchive-ticket-btn .icon { color: #97a0af; stroke-width: 2; }
        .unarchive-ticket-btn:hover { background-color: #E3FCEF; }
        .unarchive-ticket-btn:hover .icon { color: #006644; }


       
        .ticket-box.is-archived {
            opacity: 0.5; 
            background-color: #f4f7fa;
        }
        .ticket-box.is-archived:hover {
            transform: none;
            box-shadow: 0 1px 3px rgba(23, 43, 77, 0.1), 0 1px 2px rgba(23, 43, 77, 0.08); /* Κανονική σκιά */
        }
        .ticket-box.is-archived input[type="text"] {
            background-color: #eef2f7; 
        }
        
        
        #add-ticket-btn {
            width: 100%; padding: 12px; font-size: 1rem;
            font-weight: 600; color: white; background-color: #0052cc; 
            border: none; border-radius: 5px; cursor: pointer;
            box-shadow: 0 2px 4px rgba(0, 82, 204, 0.2);
        }
        #add-ticket-btn:hover {
            background-color: #0041a3;
            box-shadow: 0 4px 10px rgba(0, 82, 204, 0.35);
            transform: translateY(-2px);
        }
        #add-ticket-btn .icon {
            width: 18px;
            height: 18px;
            stroke-width: 2.5; 
        }

        
        #logout-button {
            width: 100%; padding: 10px; font-size: 0.9rem; font-weight: 500;
            color: #de350b; background-color: #fbeae5;
            border: 1px solid #ffbdad;
            border-radius: 5px; cursor: pointer;
            margin-top: auto; 
            margin-bottom: 10px;
            box-shadow: 0 1px 2px rgba(0,0,0,0.08);
        }
        #logout-button:hover { background-color: #ffddd3; border-color: #ff9f8f; transform: translateY(-1px); box-shadow: 0 2px 4px rgba(0,0,0,0.1); }
        #logout-button .icon {
            stroke-width: 2;
            color: #de350b;
        }
    </style>
</head>
<body>

    <div id="login-screen">
        <div class="login-box">
            <div id="zari-logo">
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path>
                    <polyline points="14 2 14 8 20 8"></polyline>
                    <line x1="16" y1="13" x2="8" y2="13"></line>
                    <line x1="16" y1="17" x2="8" y2="17"></line>
                    <polyline points="10 9 9 9 8 9"></polyline>
                </svg>
                <span>Zari</span>
            </div>
            
            <form id="login-form">
                <div class="input-group">
                    <label for="username">Όνομα Χρήστη</label>
                    <input type="text" id="username" placeholder="π.χ. admin" maxlength="30">
                </div>
                <div class="input-group">
                    <label for="password">Κωδικός Πρόσβασης</label>
                    <input type="password" id="password" placeholder="••••••••">
                </div>
                <button type="submit" id="login-button">Σύνδεση</button>
            </form>
        </div>
    </div>

    <div id="main-app" class="ticket-app-container">
        
        <main class="ticket-board" id="ticket-board-area">
            <div id="empty-board-message">
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path>
                    <polyline points="14 2 14 8 20 8"></polyline>
                    <line x1="12" y1="18" x2="12" y2="12"></line>
                    <line x1="9" y1="15" x2="15" y2="15"></line>
                </svg>
                Δεν υπάρχουν ενεργά tickets.
                <span style="font-size: 0.9rem; color: #97a0af; display: block; margin-top: 4px;">Πατήστε "Προσθήκη Ticket" για να ξεκινήσετε.</span>
            </div>
            </main>

        <aside class="options-sidebar">
            <h3>Επιλογές</h3>
            
            <div class="user-profile">
                <span class="welcome-text">Καλώς ήρθες,</span>
                <span id="welcome-username">User</span>
            </div>
            
            <button id="add-ticket-btn" class="btn-with-icon">
                <svg class="icon" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <line x1="12" y1="5" x2="12" y2="19"></line>
                    <line x1="5" y1="12" x2="19" y2="12"></line>
                </svg>
                <span>Προσθήκη Ticket</span>
            </button>
            
            <div id="other-options" style="flex-grow: 1;"></div> 
            
            <button id="logout-button" class="btn-with-icon">
                <svg class="icon" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"></path>
                    <polyline points="16 17 21 12 16 7"></polyline>
                    <line x1="21" y1="12" x2="9" y2="12"></line>
                </svg>
                <span>Αποσύνδεση</span>
            </button>
        </aside>
    </div>

    
    <script>
        
        
        const ICONS = {
            delete: `<svg class="icon" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>`,
            save: `<svg class="icon" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"></polyline></svg>`,
            edit: `<svg class="icon" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 20h9"></path><path d="M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4L16.5 3.5z"></path></svg>`,
           
            archive: `<svg class="icon" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="21 8 21 21 3 21 3 8"></polyline><rect x="1" y="3" width="22" height="5"></rect><line x1="10" y1="12" x2="14" y2="12"></line></svg>`,
            unarchive: `<svg class="icon" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="21 8 21 21 3 21 3 8"></polyline><rect x="1" y="3" width="22" height="5"></rect><line x1="12" y1="16" x2="12" y2="10"></line><polyline points="15 13 12 10 9 13"></polyline></svg>`
        };

       
        const loginScreen = document.getElementById('login-screen');
        const mainApp = document.getElementById('main-app');
        const loginForm = document.getElementById('login-form');
        const logoutButton = document.getElementById('logout-button');
        const usernameInput = document.getElementById('username');
        const passwordInput = document.getElementById('password');
        const welcomeUsername = document.getElementById('welcome-username');

      
        const addButton = document.getElementById('add-ticket-btn');
        const board = document.getElementById('ticket-board-area');
        const emptyMessage = document.getElementById('empty-board-message');

        
        function checkEmptyState() {
            if (board.getElementsByClassName('ticket-box').length === 0) {
                emptyMessage.style.display = 'block';
            } else {
                emptyMessage.style.display = 'none';
            }
        }

       
        loginForm.addEventListener('submit', function(event) {
            event.preventDefault(); 
            const username = usernameInput.value.trim();
            if (username !== '' && passwordInput.value.trim() !== '') {
                loginScreen.style.display = 'none'; 
                mainApp.style.display = 'flex';     
                welcomeUsername.textContent = username; 
                checkEmptyState();
            } else {
                alert('Παρακαλώ συμπληρώστε όνομα χρήστη και κωδικό!');
            }
        });
        logoutButton.addEventListener('click', function() {
            mainApp.style.display = 'none';      
            loginScreen.style.display = 'flex';  
            usernameInput.value = ''; 
            passwordInput.value = '';
            welcomeUsername.textContent = 'User'; 
        });



        function createNewTicket() {
            
            const ticketBox = document.createElement('div');
            ticketBox.classList.add('ticket-box');

           
            const topControls = document.createElement('div');
            topControls.classList.add('card-top-controls');

          
            const archiveButton = document.createElement('button');
            archiveButton.classList.add('archive-ticket-btn');
            archiveButton.innerHTML = ICONS.archive;
            
           
            const unarchiveButton = document.createElement('button');
            unarchiveButton.classList.add('unarchive-ticket-btn');
            unarchiveButton.innerHTML = ICONS.unarchive;
            
            const deleteButton = document.createElement('button');
            deleteButton.classList.add('delete-ticket-btn');
            deleteButton.innerHTML = ICONS.delete; 
            
            topControls.appendChild(archiveButton);
            topControls.appendChild(unarchiveButton);
            topControls.appendChild(deleteButton);
            
          
            const statusBadge = document.createElement('div');
            statusBadge.classList.add('status-badge');
            statusBadge.textContent = 'Αποθηκεύτηκε';

            const nameLabel = document.createElement('label');
            nameLabel.textContent = 'Όνομα Υπευθύνου:';
            const nameInput = document.createElement('input');
            nameInput.type = 'text';
            nameInput.placeholder = 'Γράψε το όνομά σου...';
            
            
            const saveButton = document.createElement('button');
            saveButton.classList.add('ticket-save-btn', 'btn-with-icon');
            saveButton.innerHTML = ICONS.save + '<span>Αποθήκευση</span>';

            const editButton = document.createElement('button');
            editButton.classList.add('ticket-edit-btn', 'btn-with-icon');
            editButton.innerHTML = ICONS.edit + '<span>Επεξεργασία</span>';
            editButton.style.display = 'none';

            const controlsContainer = document.createElement('div');
            controlsContainer.classList.add('ticket-controls');
            controlsContainer.appendChild(saveButton);
            controlsContainer.appendChild(editButton);

            

            function saveTicketLogic() {
                nameInput.disabled = true;
                ticketBox.classList.add('saved'); 
                saveButton.style.display = 'none';
                editButton.style.display = 'flex'; 
            }

            function editTicketLogic() {
                nameInput.disabled = false;
                ticketBox.classList.remove('saved'); 
                editButton.style.display = 'none';
                saveButton.style.display = 'flex'; 
                nameInput.focus();
            }
            
            
            function archiveTicketLogic() {
                ticketBox.classList.add('is-archived');
                nameInput.disabled = true; 
                
                
                saveButton.style.display = 'none';
                editButton.style.display = 'none';
                deleteButton.style.display = 'none';
                archiveButton.style.display = 'none';
                unarchiveButton.style.display = 'flex';
            }
            
            
            function unarchiveTicketLogic() {
                ticketBox.classList.remove('is-archived');
                
              
                deleteButton.style.display = 'flex';
                archiveButton.style.display = 'flex';
                unarchiveButton.style.display = 'none';
                
               
                if (ticketBox.classList.contains('saved')) {
                    nameInput.disabled = true;
                    saveButton.style.display = 'none';
                    editButton.style.display = 'flex';
                } else {
                    nameInput.disabled = false;
                    saveButton.style.display = 'flex';
                    editButton.style.display = 'none';
                }
            }
            
            
            deleteButton.addEventListener('click', function(event) {
                event.target.closest('.ticket-box').remove();
                checkEmptyState(); 
            });
            saveButton.addEventListener('click', saveTicketLogic);
            editButton.addEventListener('click', editTicketLogic);
            
         
            archiveButton.addEventListener('click', archiveTicketLogic);
            unarchiveButton.addEventListener('click', unarchiveTicketLogic);

            nameInput.addEventListener('keydown', function(event) {
                if (event.key === 'Enter' && !nameInput.disabled) {
                    event.preventDefault();
                    saveTicketLogic();
                }
            });

            
            ticketBox.appendChild(topControls); 
            ticketBox.appendChild(statusBadge); 
            ticketBox.appendChild(nameLabel);
            ticketBox.appendChild(nameInput);
            ticketBox.appendChild(controlsContainer); 

            board.appendChild(ticketBox);
            checkEmptyState();
        }
        
        addButton.addEventListener('click', createNewTicket);
        checkEmptyState();
    </script>

</body>
</html>
