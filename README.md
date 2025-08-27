# GAUCK
AUCTION SOFTWARE 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cricket Auction Management System</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        .portal-card {
            transition: all 0.3s ease;
        }
        .portal-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
        }
        .bid-animation {
            animation: bidPulse 0.5s ease-in-out;
        }
        @keyframes bidPulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        .notification {
            animation: slideIn 0.3s ease-out;
        }
        @keyframes slideIn {
            from { transform: translateX(100%); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }
    </style>
</head>
<body class="bg-gradient-to-br from-blue-50 to-indigo-100 min-h-screen">
    <!-- Portal Selection Screen -->
    <div id="portalSelection" class="min-h-screen flex items-center justify-center p-6">
        <div class="max-w-6xl w-full">
            <div class="text-center mb-12">
                <h1 class="text-5xl font-bold text-gray-800 mb-4">🏏 Cricket Auction System</h1>
                <p class="text-xl text-gray-600">Select your portal to access the auction management system</p>
            </div>
            
            <div class="grid md:grid-cols-3 gap-8">
                <!-- Admin Portal -->
                <div class="portal-card bg-white rounded-2xl p-8 shadow-lg cursor-pointer border-2 border-transparent hover:border-red-300" onclick="showPortal('admin')">
                    <div class="text-center">
                        <div class="w-20 h-20 bg-red-100 rounded-full flex items-center justify-center mx-auto mb-6">
                            <span class="text-3xl">👑</span>
                        </div>
                        <h3 class="text-2xl font-bold text-gray-800 mb-4">Admin Portal</h3>
                        <p class="text-gray-600 mb-6">Manage teams, players, pools and auction settings</p>
                        <div class="bg-red-50 rounded-lg p-4">
                            <ul class="text-sm text-gray-700 space-y-2">
                                <li>• Create & manage teams</li>
                                <li>• Add players to pools</li>
                                <li>• Set auction parameters</li>
                                <li>• Monitor all activities</li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- Curator Portal -->
                <div class="portal-card bg-white rounded-2xl p-8 shadow-lg cursor-pointer border-2 border-transparent hover:border-green-300" onclick="showPortal('curator')">
                    <div class="text-center">
                        <div class="w-20 h-20 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-6">
                            <span class="text-3xl">🎯</span>
                        </div>
                        <h3 class="text-2xl font-bold text-gray-800 mb-4">Curator Portal</h3>
                        <p class="text-gray-600 mb-6">Handle bidders and manage live auction</p>
                        <div class="bg-green-50 rounded-lg p-4">
                            <ul class="text-sm text-gray-700 space-y-2">
                                <li>• Manage live bidding</li>
                                <li>• Select players from pool</li>
                                <li>• Track expensive players</li>
                                <li>• Control auction flow</li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- Bidder Portal -->
                <div class="portal-card bg-white rounded-2xl p-8 shadow-lg cursor-pointer border-2 border-transparent hover:border-blue-300" onclick="showPortal('bidder')">
                    <div class="text-center">
                        <div class="w-20 h-20 bg-blue-100 rounded-full flex items-center justify-center mx-auto mb-6">
                            <span class="text-3xl">💰</span>
                        </div>
                        <h3 class="text-2xl font-bold text-gray-800 mb-4">Bidder Portal</h3>
                        <p class="text-gray-600 mb-6">Place bids and manage your team</p>
                        <div class="bg-blue-50 rounded-lg p-4">
                            <ul class="text-sm text-gray-700 space-y-2">
                                <li>• Place bids on players</li>
                                <li>• View current auction</li>
                                <li>• Track your budget</li>
                                <li>• Manage your squad</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Admin Portal -->
    <div id="adminPortal" class="hidden min-h-screen p-6">
        <div class="max-w-7xl mx-auto">
            <div class="flex justify-between items-center mb-8">
                <h1 class="text-4xl font-bold text-gray-800">👑 Admin Portal</h1>
                <button onclick="showPortal('selection')" class="bg-gray-500 hover:bg-gray-600 text-white px-6 py-2 rounded-lg">Back to Home</button>
            </div>

            <div class="grid lg:grid-cols-3 gap-6 mb-8">
                <!-- Teams Management -->
                <div class="bg-white rounded-xl p-6 shadow-lg">
                    <h3 class="text-xl font-bold mb-4 text-red-600">Teams Management</h3>
                    <div class="space-y-4">
                        <div>
                            <input type="text" id="teamName" placeholder="Team Name" class="w-full p-3 border rounded-lg">
                        </div>
                        <div>
                            <input type="number" id="teamBudget" placeholder="Budget (₹ Crores)" class="w-full p-3 border rounded-lg">
                        </div>
                        <button onclick="addTeam()" class="w-full bg-red-500 hover:bg-red-600 text-white py-2 rounded-lg">Add Team</button>
                    </div>
                    <div id="teamsList" class="mt-4 space-y-2"></div>
                </div>

                <!-- Player Pools -->
                <div class="bg-white rounded-xl p-6 shadow-lg">
                    <h3 class="text-xl font-bold mb-4 text-green-600">Player Pools</h3>
                    <div class="space-y-4">
                        <select id="playerPool" class="w-full p-3 border rounded-lg">
                            <option value="batsman">Batsman Pool</option>
                            <option value="bowler">Bowler Pool</option>
                            <option value="allrounder">All-rounder Pool</option>
                            <option value="wicketkeeper">Wicket-keeper Pool</option>
                        </select>
                        <input type="text" id="playerName" placeholder="Player Name" class="w-full p-3 border rounded-lg">
                        <input type="number" id="basePrice" placeholder="Base Price (₹ Lakhs)" class="w-full p-3 border rounded-lg">
                        <button onclick="addPlayer()" class="w-full bg-green-500 hover:bg-green-600 text-white py-2 rounded-lg">Add Player</button>
                    </div>
                </div>

                <!-- Auction Settings -->
                <div class="bg-white rounded-xl p-6 shadow-lg">
                    <h3 class="text-xl font-bold mb-4 text-blue-600">Auction Settings</h3>
                    <div class="space-y-4">
                        <div>
                            <label class="block text-sm font-medium mb-2">Bid Increment (₹ Lakhs)</label>
                            <input type="number" id="bidIncrement" value="10" class="w-full p-3 border rounded-lg">
                        </div>
                        <div>
                            <label class="block text-sm font-medium mb-2">Timer Duration (seconds)</label>
                            <input type="number" id="timerDuration" value="30" class="w-full p-3 border rounded-lg">
                        </div>
                        <button onclick="startAuction()" class="w-full bg-blue-500 hover:bg-blue-600 text-white py-2 rounded-lg">Start Auction</button>
                    </div>
                </div>
            </div>

            <!-- Player Pools Display -->
            <div class="bg-white rounded-xl p-6 shadow-lg">
                <h3 class="text-2xl font-bold mb-6">Player Pools Overview</h3>
                <div class="grid md:grid-cols-4 gap-4">
                    <div id="batsmanPool" class="bg-yellow-50 p-4 rounded-lg">
                        <h4 class="font-bold text-yellow-700 mb-3">🏏 Batsmen</h4>
                        <div class="space-y-2" id="batsmanList"></div>
                    </div>
                    <div id="bowlerPool" class="bg-red-50 p-4 rounded-lg">
                        <h4 class="font-bold text-red-700 mb-3">⚡ Bowlers</h4>
                        <div class="space-y-2" id="bowlerList"></div>
                    </div>
                    <div id="allrounderPool" class="bg-green-50 p-4 rounded-lg">
                        <h4 class="font-bold text-green-700 mb-3">🌟 All-rounders</h4>
                        <div class="space-y-2" id="allrounderList"></div>
                    </div>
                    <div id="wicketkeeperPool" class="bg-blue-50 p-4 rounded-lg">
                        <h4 class="font-bold text-blue-700 mb-3">🧤 Wicket-keepers</h4>
                        <div class="space-y-2" id="wicketkeeperList"></div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Curator Portal -->
    <div id="curatorPortal" class="hidden min-h-screen p-6">
        <div class="max-w-7xl mx-auto">
            <div class="flex justify-between items-center mb-8">
                <h1 class="text-4xl font-bold text-gray-800">🎯 Curator Portal</h1>
                <button onclick="showPortal('selection')" class="bg-gray-500 hover:bg-gray-600 text-white px-6 py-2 rounded-lg">Back to Home</button>
            </div>

            <div class="grid lg:grid-cols-3 gap-6 mb-8">
                <!-- Current Auction -->
                <div class="lg:col-span-2 bg-white rounded-xl p-6 shadow-lg">
                    <h3 class="text-2xl font-bold mb-6 text-green-600">Live Auction</h3>
                    <div id="currentAuction" class="text-center py-8">
                        <p class="text-gray-500">No active auction. Select a player to start bidding.</p>
                    </div>
                    
                    <div id="auctionActive" class="hidden">
                        <div class="text-center mb-6">
                            <div class="text-6xl mb-4" id="currentPlayerEmoji">🏏</div>
                            <h4 class="text-3xl font-bold mb-2" id="currentPlayerName">Player Name</h4>
                            <p class="text-lg text-gray-600 mb-4" id="currentPlayerType">Position</p>
                            <div class="text-4xl font-bold text-green-600 mb-4">₹<span id="currentBid">0</span> Lakhs</div>
                            <div class="text-lg mb-4">Base Price: ₹<span id="currentBasePrice">0</span> Lakhs</div>
                            <div class="text-2xl font-bold text-red-600" id="timer">30</div>
                        </div>
                        
                        <div class="flex justify-center space-x-4 mb-6">
                            <button onclick="pauseAuction()" class="bg-yellow-500 hover:bg-yellow-600 text-white px-6 py-2 rounded-lg">Pause</button>
                            <button onclick="soldPlayer()" class="bg-green-500 hover:bg-green-600 text-white px-6 py-2 rounded-lg">SOLD!</button>
                            <button onclick="unsoldPlayer()" class="bg-red-500 hover:bg-red-600 text-white px-6 py-2 rounded-lg">Unsold</button>
                        </div>
                    </div>
                </div>

                <!-- Player Selection -->
                <div class="bg-white rounded-xl p-6 shadow-lg">
                    <h3 class="text-xl font-bold mb-4 text-blue-600">Select Next Player</h3>
                    <div class="space-y-4">
                        <select id="curatorPoolSelect" class="w-full p-3 border rounded-lg" onchange="loadPoolPlayers()">
                            <option value="">Select Pool</option>
                            <option value="batsman">Batsmen</option>
                            <option value="bowler">Bowlers</option>
                            <option value="allrounder">All-rounders</option>
                            <option value="wicketkeeper">Wicket-keepers</option>
                        </select>
                        <div id="poolPlayersList" class="space-y-2 max-h-60 overflow-y-auto"></div>
                    </div>
                </div>
            </div>

            <!-- Bidding Activity & Expensive Players -->
            <div class="grid lg:grid-cols-2 gap-6">
                <div class="bg-white rounded-xl p-6 shadow-lg">
                    <h3 class="text-xl font-bold mb-4 text-purple-600">Live Bidding Activity</h3>
                    <div id="biddingActivity" class="space-y-3 max-h-60 overflow-y-auto">
                        <p class="text-gray-500 text-center py-4">No bidding activity yet</p>
                    </div>
                </div>

                <div class="bg-white rounded-xl p-6 shadow-lg">
                    <h3 class="text-xl font-bold mb-4 text-orange-600">Most Expensive Players</h3>
                    <div id="expensivePlayers" class="space-y-3">
                        <p class="text-gray-500 text-center py-4">No players sold yet</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Bidder Portal -->
    <div id="bidderPortal" class="hidden min-h-screen p-6">
        <div class="max-w-7xl mx-auto">
            <div class="flex justify-between items-center mb-8">
                <h1 class="text-4xl font-bold text-gray-800">💰 Bidder Portal</h1>
                <button onclick="showPortal('selection')" class="bg-gray-500 hover:bg-gray-600 text-white px-6 py-2 rounded-lg">Back to Home</button>
            </div>

            <!-- Team Selection -->
            <div class="bg-white rounded-xl p-6 shadow-lg mb-6">
                <h3 class="text-xl font-bold mb-4">Select Your Team</h3>
                <select id="bidderTeamSelect" class="w-full p-3 border rounded-lg" onchange="selectBidderTeam()">
                    <option value="">Choose your team</option>
                </select>
            </div>

            <div class="grid lg:grid-cols-3 gap-6">
                <!-- Current Auction View -->
                <div class="lg:col-span-2 bg-white rounded-xl p-6 shadow-lg">
                    <h3 class="text-2xl font-bold mb-6 text-blue-600">Current Auction</h3>
                    <div id="bidderAuctionView" class="text-center py-8">
                        <p class="text-gray-500">No active auction</p>
                    </div>
                    
                    <div id="bidderAuctionActive" class="hidden">
                        <div class="text-center mb-6">
                            <div class="text-6xl mb-4" id="bidderPlayerEmoji">🏏</div>
                            <h4 class="text-3xl font-bold mb-2" id="bidderPlayerName">Player Name</h4>
                            <p class="text-lg text-gray-600 mb-4" id="bidderPlayerType">Position</p>
                            <div class="text-4xl font-bold text-green-600 mb-4">₹<span id="bidderCurrentBid">0</span> Lakhs</div>
                            <div class="text-lg mb-4">Your Team: <span id="selectedTeamName" class="font-bold">Not Selected</span></div>
                            <div class="text-lg mb-4">Budget Remaining: ₹<span id="remainingBudget">0</span> Crores</div>
                            <div class="text-2xl font-bold text-red-600 mb-6" id="bidderTimer">30</div>
                        </div>
                        
                        <div class="flex justify-center space-x-4">
                            <button id="placeBidBtn" onclick="placeBid()" class="bg-blue-500 hover:bg-blue-600 text-white px-8 py-3 rounded-lg text-lg font-bold disabled:bg-gray-400" disabled>
                                Place Bid (₹<span id="nextBidAmount">0</span> Lakhs)
                            </button>
                        </div>
                        
                        <div class="mt-4 text-center">
                            <p class="text-sm text-gray-600">Current highest bidder: <span id="highestBidder" class="font-bold">None</span></p>
                        </div>
                    </div>
                </div>

                <!-- Team Squad -->
                <div class="bg-white rounded-xl p-6 shadow-lg">
                    <h3 class="text-xl font-bold mb-4 text-green-600">Your Squad</h3>
                    <div id="teamSquad" class="space-y-3">
                        <p class="text-gray-500 text-center py-4">Select a team to view squad</p>
                    </div>
                    <div class="mt-4 pt-4 border-t">
                        <div class="text-sm text-gray-600">
                            <div>Players: <span id="squadCount">0</span>/25</div>
                            <div>Spent: ₹<span id="totalSpent">0</span> Crores</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Notifications -->
    <div id="notifications" class="fixed top-4 right-4 z-50 space-y-2"></div>

    <script>
        // Global Data Storage
        let teams = [];
        let players = {
            batsman: [],
            bowler: [],
            allrounder: [],
            wicketkeeper: []
        };
        let currentAuction = null;
        let auctionTimer = null;
        let timeLeft = 30;
        let soldPlayers = [];
        let currentBidder = null;
        let selectedTeam = null;
        let bidIncrement = 10;

        // Portal Navigation
        function showPortal(portal) {
            document.getElementById('portalSelection').classList.add('hidden');
            document.getElementById('adminPortal').classList.add('hidden');
            document.getElementById('curatorPortal').classList.add('hidden');
            document.getElementById('bidderPortal').classList.add('hidden');
            
            if (portal === 'selection') {
                document.getElementById('portalSelection').classList.remove('hidden');
            } else {
                document.getElementById(portal + 'Portal').classList.remove('hidden');
                if (portal === 'bidder') {
                    loadBidderTeams();
                }
            }
        }

        // Notification System
        function showNotification(message, type = 'info') {
            const notification = document.createElement('div');
            notification.className = `notification p-4 rounded-lg shadow-lg text-white ${
                type === 'success' ? 'bg-green-500' : 
                type === 'error' ? 'bg-red-500' : 
                type === 'warning' ? 'bg-yellow-500' : 'bg-blue-500'
            }`;
            notification.textContent = message;
            
            document.getElementById('notifications').appendChild(notification);
            
            setTimeout(() => {
                notification.remove();
            }, 3000);
        }

        // Admin Functions
        function addTeam() {
            const name = document.getElementById('teamName').value.trim();
            const budget = parseFloat(document.getElementById('teamBudget').value);
            
            if (!name || !budget) {
                showNotification('Please enter team name and budget', 'error');
                return;
            }
            
            const team = {
                id: Date.now(),
                name: name,
                budget: budget,
                spent: 0,
                players: []
            };
            
            teams.push(team);
            updateTeamsList();
            document.getElementById('teamName').value = '';
            document.getElementById('teamBudget').value = '';
            showNotification(`Team ${name} added successfully!`, 'success');
        }

        function updateTeamsList() {
            const list = document.getElementById('teamsList');
            list.innerHTML = teams.map(team => `
                <div class="flex justify-between items-center p-2 bg-gray-50 rounded">
                    <span class="font-medium">${team.name}</span>
                    <span class="text-sm text-gray-600">₹${team.budget} Cr</span>
                </div>
            `).join('');
        }

        function addPlayer() {
            const pool = document.getElementById('playerPool').value;
            const name = document.getElementById('playerName').value.trim();
            const basePrice = parseFloat(document.getElementById('basePrice').value);
            
            if (!name || !basePrice) {
                showNotification('Please enter player name and base price', 'error');
                return;
            }
            
            const player = {
                id: Date.now(),
                name: name,
                type: pool,
                basePrice: basePrice,
                sold: false,
                soldTo: null,
                finalPrice: 0
            };
            
            players[pool].push(player);
            updatePlayerPools();
            document.getElementById('playerName').value = '';
            document.getElementById('basePrice').value = '';
            showNotification(`${name} added to ${pool} pool!`, 'success');
        }

        function updatePlayerPools() {
            const pools = ['batsman', 'bowler', 'allrounder', 'wicketkeeper'];
            pools.forEach(pool => {
                const list = document.getElementById(pool + 'List');
                list.innerHTML = players[pool].filter(p => !p.sold).map(player => `
                    <div class="flex justify-between items-center p-2 bg-white rounded border text-sm">
                        <span class="font-medium">${player.name}</span>
                        <span class="text-gray-600">₹${player.basePrice}L</span>
                    </div>
                `).join('');
            });
        }

        function startAuction() {
            bidIncrement = parseInt(document.getElementById('bidIncrement').value) || 10;
            timeLeft = parseInt(document.getElementById('timerDuration').value) || 30;
            showNotification('Auction system is now active!', 'success');
        }

        // Curator Functions
        function loadPoolPlayers() {
            const pool = document.getElementById('curatorPoolSelect').value;
            const list = document.getElementById('poolPlayersList');
            
            if (!pool) {
                list.innerHTML = '';
                return;
            }
            
            const availablePlayers = players[pool].filter(p => !p.sold);
            list.innerHTML = availablePlayers.map(player => `
                <button onclick="startPlayerAuction('${pool}', ${player.id})" 
                        class="w-full text-left p-3 bg-gray-50 hover:bg-blue-50 rounded-lg border">
                    <div class="font-medium">${player.name}</div>
                    <div class="text-sm text-gray-600">Base: ₹${player.basePrice} Lakhs</div>
                </button>
            `).join('');
        }

        function startPlayerAuction(pool, playerId) {
            const player = players[pool].find(p => p.id === playerId);
            if (!player) return;
            
            currentAuction = {
                player: player,
                currentBid: player.basePrice,
                highestBidder: null,
                bids: []
            };
            
            timeLeft = parseInt(document.getElementById('timerDuration').value) || 30;
            
            updateAuctionDisplay();
            startTimer();
            showNotification(`Auction started for ${player.name}!`, 'success');
        }

        function updateAuctionDisplay() {
            if (!currentAuction) return;
            
            const player = currentAuction.player;
            const emoji = {
                batsman: '🏏',
                bowler: '⚡',
                allrounder: '🌟',
                wicketkeeper: '🧤'
            }[player.type];
            
            // Update curator view
            document.getElementById('currentAuction').classList.add('hidden');
            document.getElementById('auctionActive').classList.remove('hidden');
            document.getElementById('currentPlayerEmoji').textContent = emoji;
            document.getElementById('currentPlayerName').textContent = player.name;
            document.getElementById('currentPlayerType').textContent = player.type.charAt(0).toUpperCase() + player.type.slice(1);
            document.getElementById('currentBid').textContent = currentAuction.currentBid;
            document.getElementById('currentBasePrice').textContent = player.basePrice;
            
            // Update bidder view
            document.getElementById('bidderAuctionView').classList.add('hidden');
            document.getElementById('bidderAuctionActive').classList.remove('hidden');
            document.getElementById('bidderPlayerEmoji').textContent = emoji;
            document.getElementById('bidderPlayerName').textContent = player.name;
            document.getElementById('bidderPlayerType').textContent = player.type.charAt(0).toUpperCase() + player.type.slice(1);
            document.getElementById('bidderCurrentBid').textContent = currentAuction.currentBid;
            document.getElementById('nextBidAmount').textContent = currentAuction.currentBid + bidIncrement;
            document.getElementById('highestBidder').textContent = currentAuction.highestBidder || 'None';
            
            updateBidButton();
        }

        function startTimer() {
            if (auctionTimer) clearInterval(auctionTimer);
            
            auctionTimer = setInterval(() => {
                timeLeft--;
                document.getElementById('timer').textContent = timeLeft;
                document.getElementById('bidderTimer').textContent = timeLeft;
                
                if (timeLeft <= 0) {
                    clearInterval(auctionTimer);
                    if (currentAuction.highestBidder) {
                        soldPlayer();
                    } else {
                        unsoldPlayer();
                    }
                }
            }, 1000);
        }

        function pauseAuction() {
            if (auctionTimer) {
                clearInterval(auctionTimer);
                showNotification('Auction paused', 'warning');
            }
        }

        function soldPlayer() {
            if (!currentAuction) return;
            
            const player = currentAuction.player;
            const team = teams.find(t => t.name === currentAuction.highestBidder);
            
            if (team) {
                player.sold = true;
                player.soldTo = team.name;
                player.finalPrice = currentAuction.currentBid;
                team.players.push(player);
                team.spent += currentAuction.currentBid / 100; // Convert lakhs to crores
                
                soldPlayers.push({
                    player: player,
                    team: team.name,
                    price: currentAuction.currentBid
                });
                
                soldPlayers.sort((a, b) => b.price - a.price);
                updateExpensivePlayers();
                showNotification(`${player.name} SOLD to ${team.name} for ₹${currentAuction.currentBid} Lakhs!`, 'success');
            }
            
            endAuction();
        }

        function unsoldPlayer() {
            if (!currentAuction) return;
            showNotification(`${currentAuction.player.name} went UNSOLD`, 'warning');
            endAuction();
        }

        function endAuction() {
            if (auctionTimer) clearInterval(auctionTimer);
            currentAuction = null;
            
            // Reset curator view
            document.getElementById('currentAuction').classList.remove('hidden');
            document.getElementById('auctionActive').classList.add('hidden');
            
            // Reset bidder view
            document.getElementById('bidderAuctionView').classList.remove('hidden');
            document.getElementById('bidderAuctionActive').classList.add('hidden');
            
            updatePlayerPools();
            loadPoolPlayers();
        }

        function updateExpensivePlayers() {
            const list = document.getElementById('expensivePlayers');
            if (soldPlayers.length === 0) {
                list.innerHTML = '<p class="text-gray-500 text-center py-4">No players sold yet</p>';
                return;
            }
            
            list.innerHTML = soldPlayers.slice(0, 5).map((sale, index) => `
                <div class="flex justify-between items-center p-3 bg-gradient-to-r from-yellow-50 to-orange-50 rounded-lg border">
                    <div>
                        <div class="font-bold">${index + 1}. ${sale.player.name}</div>
                        <div class="text-sm text-gray-600">${sale.team}</div>
                    </div>
                    <div class="text-right">
                        <div class="font-bold text-green-600">₹${sale.price}L</div>
                    </div>
                </div>
            `).join('');
        }

        // Bidder Functions
        function loadBidderTeams() {
            const select = document.getElementById('bidderTeamSelect');
            select.innerHTML = '<option value="">Choose your team</option>' + 
                teams.map(team => `<option value="${team.name}">${team.name}</option>`).join('');
        }

        function selectBidderTeam() {
            const teamName = document.getElementById('bidderTeamSelect').value;
            selectedTeam = teams.find(t => t.name === teamName);
            
            if (selectedTeam) {
                document.getElementById('selectedTeamName').textContent = selectedTeam.name;
                updateBudgetDisplay();
                updateTeamSquad();
                updateBidButton();
                showNotification(`Selected team: ${selectedTeam.name}`, 'success');
            }
        }

        function updateBudgetDisplay() {
            if (selectedTeam) {
                const remaining = selectedTeam.budget - selectedTeam.spent;
                document.getElementById('remainingBudget').textContent = remaining.toFixed(1);
            }
        }

        function updateTeamSquad() {
            const squadDiv = document.getElementById('teamSquad');
            
            if (!selectedTeam) {
                squadDiv.innerHTML = '<p class="text-gray-500 text-center py-4">Select a team to view squad</p>';
                return;
            }
            
            if (selectedTeam.players.length === 0) {
                squadDiv.innerHTML = '<p class="text-gray-500 text-center py-4">No players in squad yet</p>';
            } else {
                squadDiv.innerHTML = selectedTeam.players.map(player => `
                    <div class="p-3 bg-green-50 rounded-lg border">
                        <div class="font-medium">${player.name}</div>
                        <div class="text-sm text-gray-600">${player.type} • ₹${player.finalPrice}L</div>
                    </div>
                `).join('');
            }
            
            document.getElementById('squadCount').textContent = selectedTeam.players.length;
            document.getElementById('totalSpent').textContent = selectedTeam.spent.toFixed(1);
        }

        function updateBidButton() {
            const btn = document.getElementById('placeBidBtn');
            if (!btn) return;
            
            if (!selectedTeam || !currentAuction) {
                btn.disabled = true;
                return;
            }
            
            const nextBid = currentAuction.currentBid + bidIncrement;
            const remainingBudget = (selectedTeam.budget - selectedTeam.spent) * 100; // Convert to lakhs
            
            btn.disabled = nextBid > remainingBudget;
            
            if (btn.disabled) {
                btn.textContent = 'Insufficient Budget';
                btn.className = 'bg-gray-400 text-white px-8 py-3 rounded-lg text-lg font-bold cursor-not-allowed';
            } else {
                btn.textContent = `Place Bid (₹${nextBid} Lakhs)`;
                btn.className = 'bg-blue-500 hover:bg-blue-600 text-white px-8 py-3 rounded-lg text-lg font-bold';
            }
        }

        function placeBid() {
            if (!selectedTeam || !currentAuction) return;
            
            const newBid = currentAuction.currentBid + bidIncrement;
            const remainingBudget = (selectedTeam.budget - selectedTeam.spent) * 100;
            
            if (newBid > remainingBudget) {
                showNotification('Insufficient budget!', 'error');
                return;
            }
            
            currentAuction.currentBid = newBid;
            currentAuction.highestBidder = selectedTeam.name;
            currentAuction.bids.push({
                team: selectedTeam.name,
                amount: newBid,
                time: new Date()
            });
            
            // Reset timer
            timeLeft = parseInt(document.getElementById('timerDuration').value) || 30;
            
            updateAuctionDisplay();
            updateBiddingActivity();
            
            // Add animation
            document.getElementById('bidderCurrentBid').parentElement.classList.add('bid-animation');
            setTimeout(() => {
                document.getElementById('bidderCurrentBid').parentElement.classList.remove('bid-animation');
            }, 500);
            
            showNotification(`Bid placed: ₹${newBid} Lakhs!`, 'success');
        }

        function updateBiddingActivity() {
            const activity = document.getElementById('biddingActivity');
            if (!currentAuction || currentAuction.bids.length === 0) {
                activity.innerHTML = '<p class="text-gray-500 text-center py-4">No bidding activity yet</p>';
                return;
            }
            
            activity.innerHTML = currentAuction.bids.slice(-5).reverse().map(bid => `
                <div class="flex justify-between items-center p-3 bg-blue-50 rounded-lg">
                    <span class="font-medium">${bid.team}</span>
                    <span class="font-bold text-blue-600">₹${bid.amount}L</span>
                </div>
            `).join('');
        }

        // Initialize with sample data
        function initializeSampleData() {
            // Add sample teams
            teams = [
                { id: 1, name: 'Mumbai Indians', budget: 90, spent: 0, players: [] },
                { id: 2, name: 'Chennai Super Kings', budget: 90, spent: 0, players: [] },
                { id: 3, name: 'Royal Challengers Bangalore', budget: 90, spent: 0, players: [] },
                { id: 4, name: 'Delhi Capitals', budget: 90, spent: 0, players: [] }
            ];
            
            // Add sample players
            players = {
                batsman: [
                    { id: 1, name: 'Virat Kohli', type: 'batsman', basePrice: 200, sold: false, soldTo: null, finalPrice: 0 },
                    { id: 2, name: 'Rohit Sharma', type: 'batsman', basePrice: 200, sold: false, soldTo: null, finalPrice: 0 },
                    { id: 3, name: 'KL Rahul', type: 'batsman', basePrice: 170, sold: false, soldTo: null, finalPrice: 0 }
                ],
                bowler: [
                    { id: 4, name: 'Jasprit Bumrah', type: 'bowler', basePrice: 200, sold: false, soldTo: null, finalPrice: 0 },
                    { id: 5, name: 'Rashid Khan', type: 'bowler', basePrice: 150, sold: false, soldTo: null, finalPrice: 0 }
                ],
                allrounder: [
                    { id: 6, name: 'Hardik Pandya', type: 'allrounder', basePrice: 200, sold: false, soldTo: null, finalPrice: 0 },
                    { id: 7, name: 'Andre Russell', type: 'allrounder', basePrice: 150, sold: false, soldTo: null, finalPrice: 0 }
                ],
                wicketkeeper: [
                    { id: 8, name: 'MS Dhoni', type: 'wicketkeeper', basePrice: 200, sold: false, soldTo: null, finalPrice: 0 },
                    { id: 9, name: 'Rishabh Pant', type: 'wicketkeeper', basePrice: 160, sold: false, soldTo: null, finalPrice: 0 }
                ]
            };
            
            updateTeamsList();
            updatePlayerPools();
        }

        // Initialize the application
        initializeSampleData();
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9758c0b7b46759ea',t:'MTc1NjI2ODE3OS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
