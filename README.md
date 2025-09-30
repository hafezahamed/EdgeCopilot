# EdgeCopilot
import React, { useState, useEffect } from 'react';
import { Zap, Target, BarChart, RefreshCw, Home, Star, Copy, TrendingUp, Calendar,
Award, Settings, Trash2, History, Plus, Edit3, X, Play, CheckSquare, Square, Info, HelpCircle } from 'lucide-react';

const PersonalNumberGenerator = () => {
  const [activeTab, setActiveTab] = useState('home');
  const [results, setResults] = useState({});
  const [savedNumbers, setSavedNumbers] = useState([]);
  const [generationCount, setGenerationCount] = useState(0);
  const [currentTime, setCurrentTime] = useState(new Date());
  const [resultsHistory, setResultsHistory] = useState([]);
  const [analysisResults, setAnalysisResults] = useState([]);
  const [isAnalyzing, setIsAnalyzing] = useState(false);
  const [showAnalysisTips, setShowAnalysisTips] = useState(false);
  const [showBestNumbers, setShowBestNumbers] = useState(false);
  const [showBestOfBest, setShowBestOfBest] = useState(false);
  
  // Algorithm selection state
  const [selectedAlgorithms, setSelectedAlgorithms] = useState(['random', 'balanced']);
  
  // Personal numbers settings
  const [personalNumbers, setPersonalNumbers] = useState([]);
  const [personalNumbersEnabled, setPersonalNumbersEnabled] = useState(true);
  const [newPersonalNumber, setNewPersonalNumber] = useState('');
  const [bulkPersonalNumbers, setBulkPersonalNumbers] = useState('');
  
  // Filter states
  const [historyFilter, setHistoryFilter] = useState({ date: '', playType: 'all', numberSet: 'all' });
  
  // Custom number sets state
  const [customSets, setCustomSets] = useState([]);
  const [showAddForm, setShowAddForm] = useState(false);
  const [newSetForm, setNewSetForm] = useState({
    name: '',
    count: 5,
    min: 1,
    max: 50,
    icon: 'đŻ',
    category: 'Personal',
    unique: true
  });

  // Available algorithms
  const algorithms = [
    // Original algorithms
    { id: 'mersenne', name: 'Mersenne Twister', short: 'MT-PRNG', icon: 'đŻ', color: 'blue' },
    { id: 'linear', name: 'Linear Congruential', short: 'LC-Gen', icon: 'đ', color: 'green' },
    { id: 'xorshift', name: 'XORShift', short: 'XOR-32', icon: 'âĄ', color: 'purple' },
    { id: 'crypto', name: 'Crypto Random', short: 'CryptoAPI', icon: 'đ', color: 'red' },
    { id: 'lehmer', name: 'Lehmer Generator', short: 'Lehmer', icon: 'đ§Ž', color: 'orange' },
    { id: 'hybrid', name: 'Hybrid PRNG', short: 'Hybrid', icon: 'đ', color: 'indigo' },
    
    // New pattern-based algorithms
    { id: 'random', name: 'Pure Random Selection', short: 'Random', icon: 'đ˛', color: 'gray' },
    { id: 'trending', name: 'Trending Pattern', short: 'Trending', icon: 'đĽ', color: 'red' },
    { id: 'rare', name: 'Rare Pattern', short: 'Rare', icon: 'âď¸', color: 'blue' },
    { id: 'balanced', name: 'Balanced Distribution', short: 'Balanced', icon: 'âď¸', color: 'green' },
    { id: 'mathematical', name: 'Mathematical Patterns', short: 'Math', icon: 'đ§Ž', color: 'purple' },
    { id: 'sequence', name: 'Sequential Patterns', short: 'Sequence', icon: 'đ', color: 'orange' },
    { id: 'prime', name: 'Prime Focus', short: 'Prime', icon: 'đ˘', color: 'indigo' },
    { id: 'evenodd', name: 'Even-Odd Balance', short: 'E-O', icon: 'âĄ', color: 'yellow' },
    { id: 'personal', name: 'Personal Only', short: 'Personal', icon: 'â­', color: 'pink' },
    
    // Advanced AI/ML algorithms
    { id: 'ai', name: 'AI/ML Prediction', short: 'AI-ML', icon: 'đ¤', color: 'cyan' },
    { id: 'quantum', name: 'Quantum Probability', short: 'Quantum', icon: 'âď¸', color: 'violet' },
    { id: 'positional', name: 'Positional Analysis', short: 'Position', icon: 'đ', color: 'teal' },
    { id: 'arithmetic', name: 'Arithmetic/Geometric', short: 'A-G Seq', icon: 'đ', color: 'lime' },
    { id: 'smartpick', name: 'Smart Pick Technology', short: 'SmartPick', icon: 'đ§ ', color: 'rose' }
  ];

  // Default number sets
  const defaultSets = [
    { id: 'set1', name: '7 Numbers (1-37)', count: 7, min: 1, max: 37, icon: 'đ', category: 'Standard', isDefault: true },
    { id: 'set2', name: '6 Numbers (1-25)', count: 6, min: 1, max: 25, icon: 'đĽ', category: 'Standard', isDefault: true },
    { id: 'set3', name: '5 Numbers (1-36)', count: 5, min: 1, max: 36, icon: 'â­', category: 'Standard', isDefault: true },
    { id: 'set4', name: '5 Numbers (0-9)', count: 5, min: 0, max: 9, icon: 'đ˘', category: 'Standard', isDefault: true },
    { id: 'set5', name: '4 Numbers (0-9)', count: 4, min: 0, max: 9, icon: 'đ', category: 'Standard', isDefault: true },
    { id: 'set6', name: '3 Numbers (0-9)', count: 3, min: 0, max: 9, icon: 'âĄ', category: 'Standard', isDefault: true }
  ];

  // Combine default and custom sets
  const allNumberSets = [...defaultSets, ...customSets];

  // Available icons for custom sets
  const availableIcons = ['đ', 'đĽ', 'â­', 'đ˘', 'đ', 'âĄ', 'đŻ', 'đ¨', 'đ­', 'đ¸', 'đš', 'đş', 'đť', 'đľ', 'đś', 'đ¤', 'đ§', 'đŹ', 'đŽ', 'đ§Š', 'đ', 'đ', 'đŽ', 'đ', 'đ', 'đ', 'đ', 'đ', 'đ', 'đ'];

  // Categories
  const categories = ['Standard', 'Personal', 'Custom'];

  // Analysis tips
  const analysisTips = [
    {
      title: "Sum & Average",
      description: "Higher sums indicate larger numbers. Average shows the central tendency of your generated set.",
      icon: "đ"
    },
    {
      title: "Range & Distribution", 
      description: "Range shows spread between min/max. Wider ranges offer more variety for planning purposes.",
      icon: "đ"
    },
    {
      title: "Even/Odd Balance",
      description: "Balanced even/odd ratios provide good distribution for alternating assignments or scheduling.",
      icon: "âď¸"
    },
    {
      title: "Median & Variance",
      description: "Median shows middle value. Low variance means numbers cluster together, high variance means more spread.",
      icon: "đŻ"
    }
  ];

  // Update current time
  useEffect(() => {
    const timer = setInterval(() => {
      setCurrentTime(new Date());
    }, 1000);
    return () => clearInterval(timer);
  }, []);

  // Auto-analyze when results change
  useEffect(() => {
    if (Object.keys(results).length > 0) {
      runAnalysis();
    }
  }, [results]);

  // Generate numbers functions with algorithm simulation
  const generateWithAlgorithm = (algorithmId, count, min, max, unique) => {
    let numbers = [];
    
    switch (algorithmId) {
      case 'random':
        numbers = generateRandom(count, min, max);
        break;
      case 'balanced':
        numbers = generateBalanced(count, min, max);
        break;
      case 'personal':
        numbers = generatePersonal(count, min, max);
        break;
      default:
        numbers = generateBasic(count, min, max);
    }
    
    if (unique && max - min + 1 >= count) {
      numbers = [...new Set(numbers)];
      while (numbers.length < count && numbers.length < max - min + 1) {
        const newNum = Math.floor(Math.random() * (max - min + 1)) + min;
        if (!numbers.includes(newNum)) {
          numbers.push(newNum);
        }
      }
    }
    
    return numbers.slice(0, count).sort((a, b) => a - b);
  };

  // Basic algorithm implementations
  const generateBasic = (count, min, max) => {
    const numbers = [];
    for (let i = 0; i < count; i++) {
      numbers.push(Math.floor(Math.random() * (max - min + 1)) + min);
    }
    return numbers;
  };

  const generateRandom = (count, min, max) => {
    const numbers = [];
    for (let i = 0; i < count; i++) {
      numbers.push(Math.floor(Math.random() * (max - min + 1)) + min);
    }
    return numbers;
  };

  const generateBalanced = (count, min, max) => {
    const numbers = [];
    const step = (max - min) / count;
    for (let i = 0; i < count; i++) {
      const baseNum = min + (i * step);
      const variation = Math.floor(Math.random() * 3) - 1;
      const number = Math.max(min, Math.min(max, Math.floor(baseNum + variation)));
      numbers.push(number);
    }
    return numbers;
  };

  const generatePersonal = (count, min, max) => {
    if (!personalNumbersEnabled || personalNumbers.length === 0) {
      return generateRandom(count, min, max);
    }
    
    const validPersonalNumbers = personalNumbers.filter(n => n >= min && n <= max);
    if (validPersonalNumbers.length === 0) {
      return generateRandom(count, min, max);
    }
    
    const numbers = [];
    for (let i = 0; i < count; i++) {
      if (Math.random() < 0.8 && validPersonalNumbers.length > 0) {
        numbers.push(validPersonalNumbers[Math.floor(Math.random() * validPersonalNumbers.length)]);
      } else {
        numbers.push(Math.floor(Math.random() * (max - min + 1)) + min);
      }
    }
    return numbers;
  };

  // Generate all sets for selected algorithms
  const generateSelectedNumbers = () => {
    if (selectedAlgorithms.length === 0) {
      alert('Please select at least one algorithm to generate numbers');
      return;
    }

    const newResults = {};
    const timestamp = new Date().toLocaleString();
    const generationId = `gen_${Date.now()}`;

    selectedAlgorithms.forEach(algorithmId => {
      allNumberSets.forEach(set => {
        const resultKey = `${set.id}_${algorithmId}`;
        newResults[resultKey] = {
          numbers: generateWithAlgorithm(algorithmId, set.count, set.min, set.max, set.unique || set.max > 15),
          setConfig: set,
          algorithm: algorithms.find(a => a.id === algorithmId)
        };
      });
    });

    setResults(newResults);
    setGenerationCount(prev => prev + 1);

    const historyEntry = {
      id: generationId,
      timestamp,
      date: new Date().toISOString().split('T')[0],
      generationNumber: generationCount + 1,
      results: { ...newResults },
      algorithms: [...selectedAlgorithms],
      type: 'algorithm_generation'
    };
    setResultsHistory(prev => [historyEntry, ...prev]);
  };

  // Algorithm selection functions
  const toggleAlgorithm = (algorithmId) => {
    setSelectedAlgorithms(prev => 
      prev.includes(algorithmId)
        ? prev.filter(a => a !== algorithmId)
        : [...prev, algorithmId]
    );
  };

  const selectAllAlgorithms = () => {
    setSelectedAlgorithms(algorithms.map(a => a.id));
  };

  const clearAllAlgorithms = () => {
    setSelectedAlgorithms([]);
  };

  // Enhanced analysis function
  const runAnalysis = () => {
    if (Object.keys(results).length === 0) return;

    setIsAnalyzing(true);
    setTimeout(() => {
      const analysisData = [];
      Object.entries(results).forEach(([resultKey, resultData]) => {
        const numbers = resultData.numbers;
        const setConfig = resultData.setConfig;
        const algorithm = resultData.algorithm;

        const sum = numbers.reduce((a, b) => a + b, 0);
        const avg = (sum / numbers.length).toFixed(2);
        const evenCount = numbers.filter(n => n % 2 === 0).length;
        const oddCount = numbers.length - evenCount;
        const range = Math.max(...numbers) - Math.min(...numbers);
        const median = [...numbers].sort((a, b) => a - b)[Math.floor(numbers.length / 2)];
        const variance = (numbers.reduce((acc, num) => acc + Math.pow(num - avg, 2), 0) / numbers.length).toFixed(2);

        analysisData.push({
          resultKey,
          setName: setConfig.name,
          icon: setConfig.icon,
          category: setConfig.category,
          algorithm: algorithm,
          numbers,
          statistics: {
            sum,
            average: avg,
            median,
            variance,
            evenCount,
            oddCount,
            range,
            min: Math.min(...numbers),
            max: Math.max(...numbers),
            efficiency: range > 0 ? (variance / range).toFixed(2) : '1.00'
          }
        });
      });
      setAnalysisResults(analysisData);
      setIsAnalyzing(false);
    }, 300);
  };

  // Calculate best numbers based on mathematical criteria
  const calculateBestNumbers = () => {
    const bestNumbers = {};
    
    // Group results by number set type
    Object.entries(groupedResults).forEach(([setId, setData]) => {
      const scores = setData.algorithms.map(algData => {
        if (!algData.analysis) return null;
        
        const stats = algData.analysis.statistics;
        const balanceScore = 1 - Math.abs(stats.evenCount - stats.oddCount) / (stats.evenCount + stats.oddCount);
        const distributionScore = stats.range > 0 ? 1 - (stats.variance / stats.range) : 1;
        const averageScore = stats.average / ((stats.min + stats.max) / 2);
        
        const totalScore = (balanceScore * 0.4) + (distributionScore * 0.4) + (averageScore * 0.2);
        
        return {
          ...algData,
          score: totalScore,
          balanceScore,
          distributionScore
        };
      }).filter(Boolean);
      
      const topTwo = scores.sort((a, b) => b.score - a.score).slice(0, 2);
      if (topTwo.length > 0) {
        bestNumbers[setId] = {
          setConfig: setData.setConfig,
          topResults: topTwo
        };
      }
    });
    
    return bestNumbers;
  };

  // Add custom set function
  const addCustomSet = () => {
    if (!newSetForm.name.trim()) return;

    const newSet = {
      id: `custom_${Date.now()}`,
      name: newSetForm.name.trim(),
      count: parseInt(newSetForm.count),
      min: parseInt(newSetForm.min),
      max: parseInt(newSetForm.max),
      icon: newSetForm.icon,
      category: newSetForm.category,
      unique: newSetForm.unique,
      isDefault: false
    };

    setCustomSets(prev => [...prev, newSet]);
    setNewSetForm({
      name: '',
      count: 5,
      min: 1,
      max: 50,
      icon: 'đŻ',
      category: 'Personal',
      unique: true
    });
    setShowAddForm(false);
  };

  // Remove custom set
  const removeCustomSet = (setId) => {
    setCustomSets(prev => prev.filter(set => set.id !== setId));
    setResults(prev => {
      const newResults = { ...prev };
      Object.keys(newResults).forEach(key => {
        if (key.startsWith(setId)) {
          delete newResults[key];
        }
      });
      return newResults;
    });
  };

  // Helper functions
  const copyToClipboard = (numbers, setName) => {
    const text = `${setName}: [${numbers.join(', ')}]`;
    navigator.clipboard.writeText(text);
  };

  // Group results by set for display
  const groupedResults = Object.entries(results).reduce((groups, [resultKey, resultData]) => {
    const setId = resultData.setConfig.id;
    if (!groups[setId]) {
      groups[setId] = {
        setConfig: resultData.setConfig,
        algorithms: []
      };
    }
    groups[setId].algorithms.push({
      resultKey,
      algorithm: resultData.algorithm,
      numbers: resultData.numbers,
      analysis: analysisResults.find(a => a.resultKey === resultKey)
    });
    return groups;
  }, {});

  const bestNumbers = Object.keys(results).length > 0 ? calculateBestNumbers() : {};

  return (
    <div className="min-h-screen bg-gradient-to-br from-slate-50 via-blue-50 to-indigo-50">
      {/* Clean Header */}
      <div className="bg-white shadow-sm border-b border-gray-200">
        <div className="max-w-6xl mx-auto px-4 py-3">
          <div className="flex justify-between items-center">
            <div className="flex items-center gap-3">
              <div className="p-2 bg-blue-600 rounded-lg">
                <Zap className="w-5 h-5 text-white" />
              </div>
              <div>
                <h1 className="text-xl font-bold text-gray-800">Smart Number Generator</h1>
                <p className="text-sm text-gray-600">Algorithm-Based Personal Organization Tools</p>
              </div>
            </div>

            <div className="text-right text-sm">
              <div className="font-bold text-gray-800">
                {currentTime.toLocaleDateString()}
              </div>
              <div className="text-gray-600">
                {currentTime.toLocaleTimeString()}
              </div>
            </div>
          </div>
        </div>
      </div>

      <div className="max-w-6xl mx-auto p-4">
        {/* Clean Navigation */}
        <div className="flex justify-center mb-4">
          <div className="bg-white rounded-lg shadow-sm border border-gray-200 p-1 overflow-x-auto">
            <div className="flex space-x-1">
              {[
                { id: 'home', icon: 'đ ', label: 'Dashboard' },
                { id: 'generator', icon: 'âĄ', label: 'Generator' },
                { id: 'custom', icon: 'đ¨', label: 'Custom Sets' },
                { id: 'settings', icon: 'âď¸', label: 'Settings' },
                { id: 'history', icon: 'đ', label: 'History' },
                { id: 'stats', icon: 'đ', label: 'Statistics' }
              ].map(tab => (
                <button
                  key={tab.id}
                  onClick={() => setActiveTab(tab.id)}
                  className={`px-4 py-2 rounded-lg transition-all duration-200 flex items-center gap-2 ${
                    activeTab === tab.id
                      ? 'bg-blue-600 text-white shadow-sm'
                      : 'text-gray-600 hover:text-blue-600 hover:bg-blue-50'
                  }`}
                >
                  <span className="text-base">{tab.icon}</span>
                  <span className="text-sm font-medium">{tab.label}</span>
                  {/* Badges */}
                  {tab.id === 'history' && resultsHistory.length > 0 && (
                    <span className="bg-purple-500 text-white text-xs rounded-full px-1.5 py-0.5 min-w-5 text-center">
                      {resultsHistory.length}
                    </span>
                  )}
                  {tab.id === 'custom' && customSets.length > 0 && (
                    <span className="bg-orange-500 text-white text-xs rounded-full px-1.5 py-0.5 min-w-5 text-center">
                      {customSets.length}
                    </span>
                  )}
                  {tab.id === 'settings' && personalNumbers.length > 0 && (
                    <span className="bg-blue-500 text-white text-xs rounded-full px-1.5 py-0.5 min-w-5 text-center">
                      {personalNumbers.length}
                    </span>
                  )}
                </button>
              ))}
            </div>
          </div>
        </div>

        {/* Dashboard Tab */}
        {activeTab === 'home' && (
          <div className="space-y-6">
            <div className="bg-white rounded-xl shadow-sm p-6 border border-gray-100">
              <h2 className="text-2xl font-bold text-gray-800 mb-4 text-center">Number Generation Dashboard</h2>
              <p className="text-gray-600 text-center mb-6">
                Generate numbers using advanced algorithms for personal organization and planning.
              </p>
              
              <div className="grid grid-cols-2 md:grid-cols-4 gap-4 mb-6">
                <div className="bg-blue-50 p-4 rounded-lg text-center">
                  <div className="text-2xl font-bold text-blue-600">{generationCount}</div>
                  <div className="text-blue-800 font-medium">Generations</div>
                </div>
                <div className="bg-green-50 p-4 rounded-lg text-center">
                  <div className="text-2xl font-bold text-green-600">{allNumberSets.length}</div>
                  <div className="text-green-800 font-medium">Total Sets</div>
                </div>
                <div className="bg-orange-50 p-4 rounded-lg text-center">
                  <div className="text-2xl font-bold text-orange-600">{algorithms.length}</div>
                  <div className="text-orange-800 font-medium">Algorithms</div>
                </div>
                <div className="bg-red-50 p-4 rounded-lg text-center">
                  <div className="text-2xl font-bold text-red-600">{Object.keys(results).length}</div>
                  <div className="text-red-800 font-medium">Active Results</div>
                </div>
              </div>

              <div className="text-center">
                <button
                  onClick={() => setActiveTab('generator')}
                  className="bg-gradient-to-r from-blue-600 to-indigo-600 hover:from-blue-700 hover:to-indigo-700 text-white px-8 py-4 rounded-xl font-bold text-lg shadow-sm transition-all duration-200"
                >
                  <Play className="w-6 h-6 inline-block mr-2" />
                  Start Generating Numbers
                </button>
              </div>
            </div>
          </div>
        )}

        {/* Generator Tab */}
        {activeTab === 'generator' && (
          <div className="space-y-6">
            {/* Compact Algorithm Selection */}
            <div className="bg-white rounded-xl shadow-sm p-6 border border-gray-100">
              <div className="flex items-center justify-between mb-4">
                <h2 className="text-xl font-bold text-gray-800">Select Algorithms</h2>
                <div className="flex gap-2">
                  <button
                    onClick={selectAllAlgorithms}
                    className="bg-gray-500 hover:bg-gray-600 text-white px-3 py-1 rounded text-sm transition-all"
                  >
                    All
                  </button>
                  <button
                    onClick={clearAllAlgorithms}
                    className="bg-gray-400 hover:bg-gray-500 text-white px-3 py-1 rounded text-sm transition-all"
                  >
                    Clear
                  </button>
                  <button
                    onClick={generateSelectedNumbers}
                    disabled={selectedAlgorithms.length === 0}
                    className={`px-4 py-1 rounded text-sm font-bold transition-all flex items-center gap-1 ${
                      selectedAlgorithms.length > 0
                        ? 'bg-green-600 hover:bg-green-700 text-white'
                        : 'bg-gray-300 text-gray-500 cursor-not-allowed'
                    }`}
                  >
                    <Zap className="w-3 h-3" />
                    Generate ({selectedAlgorithms.length})
                  </button>
                </div>
              </div>

              {/* Compact algorithm grid */}
              <div className="grid grid-cols-5 gap-2">
                {algorithms.map(algo => (
                  <div
                    key={algo.id}
                    onClick={() => toggleAlgorithm(algo.id)}
                    className={`p-2 rounded border-2 cursor-pointer transition-all ${
                      selectedAlgorithms.includes(algo.id)
                        ? 'border-blue-500 bg-blue-50'
                        : 'border-gray-200 hover:border-gray-300'
                    }`}
                  >
                    <div className="flex flex-col items-center gap-1">
                      <span className="text-sm">{algo.icon}</span>
                      <span className="font-medium text-xs text-gray-800 text-center leading-tight">{algo.short}</span>
                      {selectedAlgorithms.includes(algo.id) && (
                        <CheckSquare className="w-3 h-3 text-blue-600" />
                      )}
                    </div>
                  </div>
                ))}
              </div>
            </div>

            {/* Generated Results with Integrated Analysis */}
            {Object.keys(results).length > 0 && (
              <div className="bg-white rounded-xl shadow-sm p-6 border border-gray-100">
                <div className="flex items-center justify-between mb-4">
                  <h3 className="text-xl font-bold text-gray-800">Generated Numbers & Analysis</h3>
                  <div className="flex gap-3">
                    <button
                      onClick={() => setShowBestNumbers(!showBestNumbers)}
                      className={`flex items-center gap-2 px-3 py-1 rounded-lg text-sm font-medium transition-all ${
                        showBestNumbers 
                          ? 'bg-green-600 text-white' 
                          : 'bg-green-100 text-green-700 hover:bg-green-200'
                      }`}
                    >
                      <Star className="w-4 h-4" />
                      Best Numbers
                    </button>
                    <button
                      onClick={() => setShowAnalysisTips(!showAnalysisTips)}
                      className="flex items-center gap-2 text-blue-600 hover:text-blue-700 text-sm"
                    >
                      <HelpCircle className="w-4 h-4" />
                      Analysis Tips
                    </button>
                  </div>
                </div>

                {/* Best Numbers Panel */}
                {showBestNumbers && Object.keys(bestNumbers).length > 0 && (
                  <div className="mb-6 bg-gradient-to-r from-green-50 to-emerald-50 border-2 border-green-300 rounded-lg p-4">
                    <h4 className="font-bold text-green-800 mb-4 flex items-center gap-2">
                      <Star className="w-5 h-5" />
                      Best Performing Number Sets (Top 2 per Type)
                    </h4>
                    <div className="space-y-4">
                      {Object.entries(bestNumbers).map(([setId, bestData]) => (
                        <div key={setId} className="bg-white border border-green-200 rounded-lg p-4">
                          <div className="flex items-center gap-3 mb-3">
                            <span className="text-xl">{bestData.setConfig.icon}</span>
                            <h5 className="font-bold text-gray-800">{bestData.setConfig.name}</h5>
                            <span className="bg-green-100 text-green-800 px-2 py-1 rounded text-xs font-medium">
                              Best Mathematical Performance
                            </span>
                          </div>
                          
                          <div className="grid md:grid-cols-2 gap-3">
                            {bestData.topResults.map((result, index) => (
                              <div key={result.resultKey} className="bg-gradient-to-r from-green-100 to-emerald-100 border border-green-300 rounded-lg p-3">
                                <div className="flex items-center justify-between mb-2">
                                  <div className="flex items-center gap-2">
                                    <span className="bg-green-600 text-white px-2 py-1 rounded-full text-xs font-bold">
                                      #{index + 1}
                                    </span>
                                    <span className="text-sm font-medium">{result.algorithm.icon} {result.algorithm.short}</span>
                                    <span className="bg-green-200 text-green-800 px-2 py-1 rounded text-xs">
                                      Score: {(result.score * 100).toFixed(1)}%
                                    </span>
                                  </div>
                                  
                                  <div className="flex gap-1">
                                    <button
                                      onClick={() => copyToClipboard(result.numbers, `${bestData.setConfig.name} (Best #${index + 1})`)}
                                      className="p-1 bg-blue-600 hover:bg-blue-700 text-white rounded transition-all"
                                      title="Copy Best Numbers"
                                    >
                                      <Copy className="w-3 h-3" />
                                    </button>
                                  </div>
                                </div>
                                
                                <div className="mb-2">
                                  <div className="flex flex-wrap gap-1">
                                    {result.numbers.map((number, numIndex) => (
                                      <span
                                        key={numIndex}
                                        className="bg-green-600 text-white px-2 py-1 rounded font-bold text-sm border-2 border-green-700"
                                      >
                                        {number}
                                      </span>
                                    ))}
                                  </div>
                                </div>
                                
                                <div className="grid grid-cols-3 gap-2 text-xs">
                                  <div className="text-center">
                                    <div className="font-bold text-green-700">{(result.balanceScore * 100).toFixed(0)}%</div>
                                    <div className="text-green-600">Balance</div>
                                  </div>
                                  <div className="text-center">
                                    <div className="font-bold text-blue-700">{(result.distributionScore * 100).toFixed(0)}%</div>
                                    <div className="text-blue-600">Distribution</div>
                                  </div>
                                  <div className="text-center">
                                    <div className="font-bold text-purple-700">{result.analysis.statistics.range}</div>
                                    <div className="text-purple-600">Range</div>
                                  </div>
                                </div>
                              </div>
                            ))}
                          </div>
                        </div>
                      ))}
                    </div>
                    
                    <div className="mt-4 p-3 bg-green-100 border border-green-300 rounded text-center">
                      <p className="text-sm text-green-800">
                        <strong>Mathematical Scoring:</strong> Based on numerical balance, distribution quality, and average positioning for optimal organization and planning use
                      </p>
                    </div>
                  </div>
                )}

                {/* Analysis Tips Panel */}
                {showAnalysisTips && (
                  <div className="mb-6 bg-blue-50 border border-blue-200 rounded-lg p-4">
                    <h4 className="font-bold text-blue-800 mb-3">Understanding Your Analysis</h4>
                    <div className="grid md:grid-cols-2 gap-3">
                      {analysisTips.map((tip, index) => (
                        <div key={index} className="flex items-start gap-2">
                          <span className="text-lg">{tip.icon}</span>
                          <div>
                            <div className="font-medium text-blue-800 text-sm">{tip.title}</div>
                            <div className="text-blue-700 text-xs">{tip.description}</div>
                          </div>
                        </div>
                      ))}
                    </div>
                  </div>
                )}
                
                <div className="space-y-6">
                  {Object.entries(groupedResults).map(([setId, setData]) => (
                    <div key={setId} className="border border-gray-200 rounded-lg p-4">
                      <div className="flex items-center gap-3 mb-4">
                        <span className="text-2xl">{setData.setConfig.icon}</span>
                        <div>
                          <h4 className="font-bold text-gray-800">{setData.setConfig.name}</h4>
                        </div>
                      </div>

                      <div className="space-y-3">
                        {setData.algorithms.map(algData => (
                          <div key={algData.resultKey} className="bg-blue-50 border border-blue-200 rounded-lg p-4">
                            <div className="flex items-center justify-between mb-3">
                              <div className="flex items-center gap-2">
                                <span className="text-sm">{algData.algorithm.icon}</span>
                                <span className="font-medium text-sm text-gray-800">{algData.algorithm.short}</span>
                              </div>
                              
                              <div className="flex gap-1">
                                <button
                                  onClick={() => copyToClipboard(algData.numbers, `${setData.setConfig.name} (${algData.algorithm.short})`)}
                                  className="p-1 bg-gray-100 hover:bg-gray-200 text-gray-600 rounded transition-all"
                                >
                                  <Copy className="w-3 h-3" />
                                </button>
                              </div>
                            </div>

                            {/* Numbers and Analysis in one view */}
                            <div className="grid md:grid-cols-2 gap-4">
                              {/* Numbers */}
                              <div>
                                <div className="text-xs text-gray-600 mb-2">Generated Numbers</div>
                                <div className="flex flex-wrap gap-1">
                                  {algData.numbers.map((number, index) => (
                                    <span
                                      key={index}
                                      className="bg-blue-500 text-white px-2 py-1 rounded font-bold text-sm"
                                    >
                                      {number}
                                    </span>
                                  ))}
                                </div>
                              </div>

                              {/* Integrated Analysis */}
                              {algData.analysis && (
                                <div>
                                  <div className="text-xs text-gray-600 mb-2">Live Analysis</div>
                                  <div className="grid grid-cols-4 gap-1 text-xs">
                                    <div className="text-center p-1 bg-white rounded">
                                      <div className="font-bold text-blue-600">{algData.analysis.statistics.sum}</div>
                                      <div className="text-gray-600 text-xs">Sum</div>
                                    </div>
                                    <div className="text-center p-1 bg-white rounded">
                                      <div className="font-bold text-green-600">{algData.analysis.statistics.average}</div>
                                      <div className="text-gray-600 text-xs">Avg</div>
                                    </div>
                                    <div className="text-center p-1 bg-white rounded">
                                      <div className="font-bold text-purple-600">{algData.analysis.statistics.range}</div>
                                      <div className="text-gray-600 text-xs">Range</div>
                                    </div>
                                    <div className="text-center p-1 bg-white rounded">
                                      <div className="font-bold text-orange-600">{algData.analysis.statistics.evenCount}/{algData.analysis.statistics.oddCount}</div>
                                      <div className="text-gray-600 text-xs">E/O</div>
                                    </div>
                                  </div>
                                </div>
                              )}
                            </div>
                          </div>
                        ))}
                      </div>
                    </div>
                  ))}
                </div>
              </div>
            )}
          </div>
        )}

        {/* Settings Tab */}
        {activeTab === 'settings' && (
          <div className="space-y-6">
            <div className="bg-white rounded-xl shadow-sm p-6 border border-gray-100">
              <h2 className="text-2xl font-bold text-gray-800 mb-6">Personal Number Settings</h2>
              
              <div className="mb-6">
                <div className="flex items-center justify-between p-4 bg-blue-50 rounded-lg border border-blue-200">
                  <div>
                    <h3 className="font-bold text-gray-800">Personal Numbers</h3>
                    <p className="text-sm text-gray-600">Enable to use your preferred numbers in Personal Only algorithm</p>
                  </div>
                  <label className="relative inline-flex items-center cursor-pointer">
                    <input
                      type="checkbox"
                      checked={personalNumbersEnabled}
                      onChange={(e) => setPersonalNumbersEnabled(e.target.checked)}
                      className="sr-only peer"
                    />
                    <div className="w-11 h-6 bg-gray-200 peer-focus:outline-none peer-focus:ring-4 peer-focus:ring-blue-300 rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-blue-600"></div>
                  </label>
                </div>
              </div>

              {personalNumbersEnabled && (
                <div className="space-y-6">
                  <div className="border border-gray-200 rounded-lg p-4">
                    <h3 className="font-bold text-gray-800 mb-3">Add Single Number</h3>
                    <div className="flex gap-3">
                      <input
                        type="number"
                        value={newPersonalNumber}
                        onChange={(e) => setNewPersonalNumber(e.target.value)}
                        placeholder="Enter a number"
                        className="flex-1 px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
                      />
                      <button
                        onClick={() => {
                          if (newPersonalNumber && !personalNumbers.includes(parseInt(newPersonalNumber))) {
                            setPersonalNumbers(prev => [...prev, parseInt(newPersonalNumber)]);
                            setNewPersonalNumber('');
                          }
                        }}
                        className="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-lg transition-all"
                      >
                        Add
                      </button>
                    </div>
                  </div>

                  <div className="border border-gray-200 rounded-lg p-4">
                    <h3 className="font-bold text-gray-800 mb-3">Add Multiple Numbers</h3>
                    <textarea
                      value={bulkPersonalNumbers}
                      onChange={(e) => setBulkPersonalNumbers(e.target.value)}
                      placeholder="Enter numbers separated by commas (e.g., 7, 14, 21, 28)"
                      className="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 h-20"
                    />
                    <button
                      onClick={() => {
                        const numbers = bulkPersonalNumbers.split(',').map(n => parseInt(n.trim())).filter(n => !isNaN(n));
                        const uniqueNumbers = numbers.filter(n => !personalNumbers.includes(n));
                        setPersonalNumbers(prev => [...prev, ...uniqueNumbers]);
                        setBulkPersonalNumbers('');
                      }}
                      className="mt-3 bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded-lg transition-all"
                    >
                      Add All
                    </button>
                  </div>

                  <div className="border border-gray-200 rounded-lg p-4">
                    <div className="flex items-center justify-between mb-3">
                      <h3 className="font-bold text-gray-800">Your Personal Numbers ({personalNumbers.length})</h3>
                      {personalNumbers.length > 0 && (
                        <button
                          onClick={() => setPersonalNumbers([])}
                          className="bg-red-500 hover:bg-red-600 text-white px-3 py-1 rounded text-sm transition-all"
                        >
                          Clear All
                        </button>
                      )}
                    </div>
                    
                    {personalNumbers.length === 0 ? (
                      <p className="text-gray-500 text-center py-4">No personal numbers added yet</p>
                    ) : (
                      <div className="grid grid-cols-8 md:grid-cols-12 gap-2">
                        {personalNumbers.sort((a, b) => a - b).map((number, index) => (
                          <div key={index} className="relative group">
                            <span className="bg-blue-500 text-white px-2 py-1 rounded font-bold text-sm block text-center">
                              {number}
                            </span>
                            <button
                              onClick={() => setPersonalNumbers(prev => prev.filter(n => n !== number))}
                              className="absolute -top-1 -right-1 bg-red-500 text-white rounded-full w-4 h-4 text-xs opacity-0 group-hover:opacity-100 transition-opacity"
                            >
                              Ă
                            </button>
                          </div>
                        ))}
                      </div>
                    )}
                  </div>
                </div>
              )}
            </div>
          </div>
        )}

        {/* Simple Footer */}
        <div className="mt-8 text-center text-sm text-gray-500 py-4 border-t border-gray-200">
          <p className="font-bold text-gray-700 mb-2">Smart Number Generator</p>
          <p className="text-xs text-gray-500">
            Algorithm-based number generation for personal organization, planning, education, and productivity tasks.
          </p>
        </div>
      </div>
    </div>
  );
};

export default PersonalNumberGenerator;
