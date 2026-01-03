import React, { useState, useEffect } from 'react';
import { BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer, PieChart, Pie, Cell } from 'recharts';
import { 
  Network, Activity, Database, Zap, Globe, TrendingUp, Users, Clock, 
  Wallet, Send, ArrowUpRight, ArrowDownRight, Copy, Check, AlertCircle,
  Shield, Key, RefreshCw, Layers, Radio, Wifi, HardDrive
} from 'lucide-react';

const App = () => {
  const [activeTab, setActiveTab] = useState('overview');
  const [blockHeight, setBlockHeight] = useState(12458763);
  const [tps, setTps] = useState(0);
  const [isWalletConnected, setIsWalletConnected] = useState(false);
  const [walletAddress, setWalletAddress] = useState('');
  const [accountBalance, setAccountBalance] = useState(2458.75);
  const [bilpBalance, setBilpBalance] = useState(12500.50);
  const [copied, setCopied] = useState(false);
  const [showTransactionModal, setShowTransactionModal] = useState(false);
  const [transactionAmount, setTransactionAmount] = useState('');
  const [transactionStatus, setTransactionStatus] = useState('');
  const [network, setNetwork] = useState('testnet');

  // Simulate live TPS counter
  useEffect(() => {
    const interval = setInterval(() => {
      setTps(Math.floor(Math.random() * 1500) + 500);
      setBlockHeight(prev => prev + 1);
    }, 3000);
    return () => clearInterval(interval);
  }, []);

  const ecosystemData = [
    { name: 'Ethereum', value: 45, color: '#627EEA' },
    { name: 'Cosmos', value: 30, color: '#2E3148' },
    { name: 'Solana', value: 25, color: '#9945FF' }
  ];

  const transactionData = [
    { time: '00:00', tps: 620 },
    { time: '04:00', tps: 890 },
    { time: '08:00', tps: 1200 },
    { time: '12:00', tps: 1450 },
    { time: '16:00', tps: 1100 },
    { time: '20:00', tps: 950 },
    { time: '24:00', tps: 780 }
  ];

  const recentTransactions = [
    { id: '0x8a7b...3f2e', type: 'Swap', chain: 'Ethereum', amount: '2.5 ETH', status: 'success', time: '2 min ago' },
    { id: 'cosmos1...a9b8', type: 'Stake', chain: 'Cosmos', amount: '120 ATOM', status: 'success', time: '5 min ago' },
    { id: '5KJp...7mQq', type: 'Transfer', chain: 'Solana', amount: '45 SOL', status: 'success', time: '8 min ago' },
    { id: '0x3c4d...9e1f', type: 'Bridge', chain: 'Ethereum→Solana', amount: '1.2 ETH', status: 'success', time: '12 min ago' },
    { id: 'cosmos2...c7d6', type: 'Vote', chain: 'Cosmos', amount: 'Proposal #42', status: 'success', time: '15 min ago' }
  ];

  const stats = [
    { title: 'Total Blocks', value: blockHeight.toLocaleString(), icon: <Database className="w-6 h-6" />, change: '+124' },
    { title: 'TPS (24h)', value: tps.toLocaleString(), icon: <Zap className="w-6 h-6" />, change: '+24%' },
    { title: 'Active Validators', value: '128', icon: <Users className="w-6 h-6" />, change: '+3' },
    { title: 'Total Transactions', value: '42.8M', icon: <Activity className="w-6 h-6" />, change: '+1.2M' }
  ];

  const handleConnectWallet = () => {
    // Simulate wallet connection
    setIsWalletConnected(true);
    setWalletAddress('0x742d35Cc6634C0532925a3b844Bc454e4438f44e');
    setTransactionStatus('connected');
    
    // Reset status after 3 seconds
    setTimeout(() => setTransactionStatus(''), 3000);
  };

  const copyAddress = () => {
    setCopied(true);
    setTimeout(() => setCopied(false), 2000);
  };

  const handleSendTransaction = () => {
    if (!transactionAmount || parseFloat(transactionAmount) <= 0) return;
    
    setTransactionStatus('pending');
    setShowTransactionModal(false);
    
    // Simulate transaction processing
    setTimeout(() => {
      setTransactionStatus('confirmed');
      setAccountBalance(prev => prev - parseFloat(transactionAmount));
      setBilpBalance(prev => prev + parseFloat(transactionAmount) * 2); // Simulate token conversion
      
      // Reset status after 3 seconds
      setTimeout(() => setTransactionStatus(''), 3000);
    }, 2000);
  };

  const toggleNetwork = () => {
    setNetwork(network === 'testnet' ? 'mainnet' : 'testnet');
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-gray-900 to-black text-white">
      {/* Header */}
      <header className="border-b border-gray-800">
        <div className="container mx-auto px-4 py-6 flex items-center justify-between">
          <div className="flex items-center space-x-3">
            <div className="bg-gradient-to-r from-purple-600 to-blue-500 p-2 rounded-lg shadow-lg">
              <Globe className="w-8 h-8" />
            </div>
            <div>
              <h1 className="text-2xl font-bold bg-gradient-to-r from-purple-400 to-blue-400 bg-clip-text text-transparent">
                Bilpcoin Network
              </h1>
              <div className="flex items-center space-x-2 mt-1">
                <button 
                  onClick={toggleNetwork}
                  className={`px-3 py-1 rounded-full text-xs font-medium flex items-center ${
                    network === 'testnet' 
                      ? 'bg-orange-900/30 text-orange-400 border border-orange-800' 
                      : 'bg-green-900/30 text-green-400 border border-green-800'
                  }`}
                >
                  <Wifi className="w-3 h-3 mr-1" />
                  {network.toUpperCase()}
                </button>
                <span className="text-gray-400 text-xs">v1.0</span>
              </div>
            </div>
          </div>
          
          <div className="flex items-center space-x-4">
            <div className="flex items-center space-x-2 bg-green-900/30 px-3 py-1 rounded-full">
              <div className="w-2 h-2 bg-green-500 rounded-full animate-pulse"></div>
              <span className="text-green-400 text-sm">Live</span>
            </div>
            
            {!isWalletConnected ? (
              <button 
                onClick={handleConnectWallet}
                className="bg-gradient-to-r from-purple-600 to-blue-600 px-6 py-2 rounded-lg hover:opacity-90 transition-opacity flex items-center space-x-2"
              >
                <Wallet className="w-4 h-4" />
                <span>Connect Wallet</span>
              </button>
            ) : (
              <div className="flex items-center space-x-3">
                {transactionStatus && (
                  <div className={`px-3 py-1 rounded-full text-xs flex items-center ${
                    transactionStatus === 'connected' ? 'bg-green-900/30 text-green-400' :
                    transactionStatus === 'pending' ? 'bg-yellow-900/30 text-yellow-400' :
                    transactionStatus === 'confirmed' ? 'bg-green-900/30 text-green-400' : ''
                  }`}>
                    {transactionStatus === 'connected' && <Check className="w-3 h-3 mr-1" />}
                    {transactionStatus === 'pending' && <RefreshCw className="w-3 h-3 mr-1 animate-spin" />}
                    {transactionStatus === 'confirmed' && <Check className="w-3 h-3 mr-1" />}
                    {transactionStatus}
                  </div>
                )}
                <div className="bg-gray-800 px-4 py-2 rounded-lg flex items-center space-x-2">
                  <div className="w-2 h-2 bg-green-500 rounded-full"></div>
                  <span className="font-mono text-sm">{walletAddress.slice(0, 6)}...{walletAddress.slice(-4)}</span>
                  <button onClick={copyAddress} className="text-gray-400 hover:text-white">
                    {copied ? <Check className="w-4 h-4" /> : <Copy className="w-4 h-4" />}
                  </button>
                </div>
                <button 
                  onClick={() => setShowTransactionModal(true)}
                  className="bg-gradient-to-r from-green-600 to-emerald-600 px-4 py-2 rounded-lg hover:opacity-90 transition-opacity flex items-center space-x-1"
                >
                  <Send className="w-4 h-4" />
                  <span>Send</span>
                </button>
              </div>
            )}
          </div>
        </div>
      </header>

      {/* Account Dashboard (when connected) */}
      {isWalletConnected && (
        <div className="bg-gray-800/20 border-b border-gray-700/50">
          <div className="container mx-auto px-4 py-4">
            <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
              <div className="bg-gray-800/30 backdrop-blur-sm rounded-xl p-4 border border-gray-700/50">
                <div className="flex items-center justify-between">
                  <div className="flex items-center space-x-2">
                    <div className="p-2 bg-blue-900/30 rounded-lg">
                      <Layers className="w-5 h-5 text-blue-400" />
                    </div>
                    <span className="text-gray-400">BILP Balance</span>
                  </div>
                  <span className="text-xl font-bold text-purple-400">{bilpBalance.toLocaleString()}</span>
                </div>
              </div>
              <div className="bg-gray-800/30 backdrop-blur-sm rounded-xl p-4 border border-gray-700/50">
                <div className="flex items-center justify-between">
                  <div className="flex items-center space-x-2">
                    <div className="p-2 bg-green-900/30 rounded-lg">
                      <Key className="w-5 h-5 text-green-400" />
                    </div>
                    <span className="text-gray-400">Native Balance</span>
                  </div>
                  <span className="text-xl font-bold text-green-400">{accountBalance.toLocaleString()}</span>
                </div>
              </div>
              <div className="bg-gray-800/30 backdrop-blur-sm rounded-xl p-4 border border-gray-700/50">
                <div className="flex items-center justify-between">
                  <div className="flex items-center space-x-2">
                    <div className="p-2 bg-purple-900/30 rounded-lg">
                      <Shield className="w-5 h-5 text-purple-400" />
                    </div>
                    <span className="text-gray-400">Security Level</span>
                  </div>
                  <span className="text-xl font-bold text-yellow-400">High</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      )}

      {/* Navigation Tabs */}
      <div className="container mx-auto px-4 py-6">
        <div className="flex space-x-1 bg-gray-800/50 p-1 rounded-xl w-fit">
          {['overview', 'transactions', 'validators', 'analytics'].map((tab) => (
            <button
              key={tab}
              onClick={() => setActiveTab(tab)}
              className={`px-4 py-2 rounded-lg capitalize transition-all ${
                activeTab === tab
                  ? 'bg-gradient-to-r from-purple-600 to-blue-600 text-white'
                  : 'text-gray-400 hover:text-white'
              }`}
            >
              {tab}
            </button>
          ))}
        </div>
      </div>

      {/* Main Content */}
      <main className="container mx-auto px-4 pb-12">
        {activeTab === 'overview' && (
          <div className="space-y-8">
            {/* Stats Grid */}
            <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
              {stats.map((stat, index) => (
                <div key={index} className="bg-gray-800/30 backdrop-blur-sm rounded-xl p-6 border border-gray-700/50 hover:border-purple-500/30 transition-colors">
                  <div className="flex items-center justify-between">
                    <div className="p-3 bg-gray-700/50 rounded-lg text-purple-400">
                      {stat.icon}
                    </div>
                    <span className="text-green-400 text-sm font-medium flex items-center">
                      <ArrowUpRight className="w-4 h-4 mr-1" />
                      {stat.change}
                    </span>
                  </div>
                  <div className="mt-4">
                    <p className="text-gray-400 text-sm">{stat.title}</p>
                    <p className="text-2xl font-bold mt-1">{stat.value}</p>
                  </div>
                </div>
              ))}
            </div>

            {/* Charts Section */}
            <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
              {/* TPS Chart */}
              <div className="bg-gray-800/30 backdrop-blur-sm rounded-xl p-6 border border-gray-700/50">
                <h3 className="text-lg font-semibold mb-4">Transactions Per Second (24h)</h3>
                <div className="h-64">
                  <ResponsiveContainer width="100%" height="100%">
                    <BarChart data={transactionData}>
                      <CartesianGrid strokeDasharray="3 3" stroke="#374151" />
                      <XAxis dataKey="time" stroke="#9CA3AF" />
                      <YAxis stroke="#9CA3AF" />
                      <Tooltip 
                        contentStyle={{ 
                          backgroundColor: '#1F2937', 
                          borderColor: '#374151',
                          borderRadius: '0.5rem'
                        }} 
                      />
                      <Bar dataKey="tps" fill="url(#colorUv)" />
                      <defs>
                        <linearGradient id="colorUv" x1="0" y1="0" x2="0" y2="1">
                          <stop offset="5%" stopColor="#8B5CF6" stopOpacity={0.8}/>
                          <stop offset="95%" stopColor="#3B82F6" stopOpacity={0.2}/>
                        </linearGradient>
                      </defs>
                    </BarChart>
                  </ResponsiveContainer>
                </div>
              </div>

              {/* Ecosystem Distribution */}
              <div className="bg-gray-800/30 backdrop-blur-sm rounded-xl p-6 border border-gray-700/50">
                <h3 className="text-lg font-semibold mb-4">Ecosystem Distribution</h3>
                <div className="h-64">
                  <ResponsiveContainer width="100%" height="100%">
                    <PieChart>
                      <Pie
                        data={ecosystemData}
                        cx="50%"
                        cy="50%"
                        innerRadius={60}
                        outerRadius={80}
                        fill="#8884d8"
                        paddingAngle={5}
                        dataKey="value"
                      >
                        {ecosystemData.map((entry, index) => (
                          <Cell key={`cell-${index}`} fill={entry.color} />
                        ))}
                      </Pie>
                      <Tooltip 
                        formatter={(value) => [`${value}%`, '']}
                        contentStyle={{ 
                          backgroundColor: '#1F2937', 
                          borderColor: '#374151',
                          borderRadius: '0.5rem'
                        }} 
                      />
                    </PieChart>
                  </ResponsiveContainer>
                </div>
                <div className="flex justify-center space-x-6 mt-4">
                  {ecosystemData.map((item) => (
                    <div key={item.name} className="flex items-center">
                      <div 
                        className="w-3 h-3 rounded-full mr-2" 
                        style={{ backgroundColor: item.color }}
                      ></div>
                      <span className="text-gray-300">{item.name}</span>
                    </div>
                  ))}
                </div>
              </div>
            </div>

            {/* Recent Transactions */}
            <div className="bg-gray-800/30 backdrop-blur-sm rounded-xl p-6 border border-gray-700/50">
              <div className="flex items-center justify-between mb-4">
                <h3 className="text-lg font-semibold">Recent Transactions</h3>
                <button className="text-purple-400 hover:text-purple-300 text-sm">View All</button>
              </div>
              <div className="overflow-x-auto">
                <table className="w-full">
                  <thead>
                    <tr className="text-left text-gray-400 text-sm">
                      <th className="pb-3">Transaction ID</th>
                      <th className="pb-3">Type</th>
                      <th className="pb-3">Chain</th>
                      <th className="pb-3">Amount</th>
                      <th className="pb-3">Status</th>
                      <th className="pb-3">Time</th>
                    </tr>
                  </thead>
                  <tbody>
                    {recentTransactions.map((tx, index) => (
                      <tr key={index} className="border-t border-gray-700/50 hover:bg-gray-700/20">
                        <td className="py-3 text-purple-400 font-mono text-sm">{tx.id}</td>
                        <td className="py-3">{tx.type}</td>
                        <td className="py-3">
                          <span className="px-2 py-1 bg-gray-700/50 rounded text-xs">{tx.chain}</span>
                        </td>
                        <td className="py-3 font-medium">{tx.amount}</td>
                        <td className="py-3">
                          <span className={`px-2 py-1 rounded text-xs ${
                            tx.status === 'success' ? 'bg-green-900/30 text-green-400' : 'bg-yellow-900/30 text-yellow-400'
                          }`}>
                            {tx.status}
                          </span>
                        </td>
                        <td className="py-3 text-gray-400">{tx.time}</td>
                      </tr>
                    ))}
                  </tbody>
                </table>
              </div>
            </div>
          </div>
        )}

        {activeTab === 'transactions' && (
          <div className="bg-gray-800/30 backdrop-blur-sm rounded-xl p-6 border border-gray-700/50">
            <h3 className="text-lg font-semibold mb-4">Transaction Explorer</h3>
            <div className="text-center py-12">
              <Activity className="w-12 h-12 text-gray-500 mx-auto mb-4" />
              <p className="text-gray-400">Transaction details will appear here</p>
            </div>
          </div>
        )}

        {activeTab === 'validators' && (
          <div className="bg-gray-800/30 backdrop-blur-sm rounded-xl p-6 border border-gray-700/50">
            <h3 className="text-lg font-semibold mb-4">Validator Set</h3>
            <div className="text-center py-12">
              <Users className="w-12 h-12 text-gray-500 mx-auto mb-4" />
              <p className="text-gray-400">Validator information will appear here</p>
            </div>
          </div>
        )}

        {activeTab === 'analytics' && (
          <div className="bg-gray-800/30 backdrop-blur-sm rounded-xl p-6 border border-gray-700/50">
            <h3 className="text-lg font-semibold mb-4">Network Analytics</h3>
            <div className="text-center py-12">
              <TrendingUp className="w-12 h-12 text-gray-500 mx-auto mb-4" />
              <p className="text-gray-400">Advanced analytics will appear here</p>
            </div>
          </div>
        )}
      </main>

      {/* Transaction Modal */}
      {showTransactionModal && (
        <div className="fixed inset-0 bg-black/50 flex items-center justify-center z-50 p-4">
          <div className="bg-gray-800 rounded-xl p-6 w-full max-w-md border border-gray-700">
            <div className="flex items-center justify-between mb-4">
              <h3 className="text-lg font-semibold">Send Transaction</h3>
              <button 
                onClick={() => setShowTransactionModal(false)}
                className="text-gray-400 hover:text-white"
              >
                <Radio className="w-5 h-5" />
              </button>
            </div>
            <div className="space-y-4">
              <div>
                <label className="block text-sm text-gray-400 mb-2">Amount</label>
                <input
                  type="number"
                  value={transactionAmount}
                  onChange={(e) => setTransactionAmount(e.target.value)}
                  placeholder="0.00"
                  className="w-full bg-gray-700/50 border border-gray-600 rounded-lg px-4 py-2 text-white focus:outline-none focus:ring-2 focus:ring-purple-500"
                />
              </div>
              <div className="flex items-center justify-between text-sm text-gray-400">
                <span>Available: {accountBalance} BILP</span>
                <button 
                  onClick={() => setTransactionAmount(accountBalance.toString())}
                  className="text-purple-400 hover:text-purple-300"
                >
                  Max
                </button>
              </div>
              <button
                onClick={handleSendTransaction}
                disabled={!transactionAmount || parseFloat(transactionAmount) <= 0}
                className="w-full bg-gradient-to-r from-green-600 to-emerald-600 py-3 rounded-lg font-medium disabled:opacity-50 disabled:cursor-not-allowed hover:opacity-90 transition-opacity"
              >
                Confirm Transaction
              </button>
            </div>
          </div>
        </div>
      )}

      {/* Footer */}
      <footer className="border-t border-gray-800 py-6">
        <div className="container mx-auto px-4 text-center text-gray-500 text-sm">
          <p>Bilpcoin Network - Hybrid blockchain infrastructure powered by Ethereum, Cosmos, and Solana</p>
          <p className="mt-2 flex items-center justify-center">
            <AlertCircle className="w-4 h-4 mr-2" />
            This is a demonstration interface. No real blockchain operations occurring.
          </p>
        </div>
      </footer>
    </div>
  );
};

export default App;
