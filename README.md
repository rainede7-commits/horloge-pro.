RésuméVoici l'implémentation complète de l'algorithme d'horloge avec la théorie des nombres (PPCM/PGCD), les couleurs W3C comme couche d'abstraction, et le parcours en W optimisé :
#include <iostream>
#include <vector>
#include <map>
#include <memory>
#include <cmath>
#include <algorithm>
#include <random>
#include <numeric>
#include <string>
#include <sstream>
#include <iomanip>

// ============================================================================
// PARTIE 1 : THÉORIE DES NOMBRES (PPCM/PGCD)
// ============================================================================

class NumberTheory {
public:
    // Calcul du PGCD (Plus Grand Commun Diviseur)
    static long long gcd(long long a, long long b) {
        while (b != 0) {
            long long temp = b;
            b = a % b;
            a = temp;
        }
        return a;
    }
    
    // Calcul du PPCM (Plus Petit Commun Multiple)
    static long long lcm(long long a, long long b) {
        return (a / gcd(a, b)) * b;
    }
    
    // Calcul du PPCM d'un vecteur de nombres
    static long long lcm_vector(const std::vector<long long>& numbers) {
        if (numbers.empty()) return 0;
        
        long long result = numbers[0];
        for (size_t i = 1; i < numbers.size(); i++) {
            result = lcm(result, numbers[i]);
        }
        return result;
    }
    
    // Calcul du PGCD d'un vecteur de nombres
    static long long gcd_vector(const std::vector<long long>& numbers) {
        if (numbers.empty()) return 0;
        
        long long result = numbers[0];
        for (size_t i = 1; i < numbers.size(); i++) {
            result = gcd(result, numbers[i]);
        }
        return result;
    }
    
    // Factorisation en nombres premiers pour analyse de complexité
    static std::map<long long, int> prime_factorization(long long n) {
        std::map<long long, int> factors;
        
        // Diviser par 2
        while (n % 2 == 0) {
            factors[2]++;
            n /= 2;
        }
        
        // Diviser par nombres impairs
        for (long long i = 3; i * i <= n; i += 2) {
            while (n % i == 0) {
                factors[i]++;
                n /= i;
            }
        }
        
        if (n > 2) {
            factors[n]++;
        }
        
        return factors;
    }
    
    // Calcul de la complexité d'un domaine
    static double compute_domain_complexity(long long ppcm, long long pgcd) {
        if (pgcd == 0) return 0.0;
        
        double ratio = static_cast<double>(ppcm) / pgcd;
        auto ppcm_factors = prime_factorization(ppcm);
        auto pgcd_factors = prime_factorization(pgcd);
        
        // Complexité basée sur le ratio et le nombre de facteurs premiers
        double complexity = std::log2(ratio + 1) * (ppcm_factors.size() + pgcd_factors.size());
        
        return complexity;
    }
};

// ============================================================================
// PARTIE 2 : COULEURS W3C COMME COUCHE D'ABSTRACTION
// ============================================================================

struct W3CColor {
    std::string name;
    unsigned int hex_code;
    int r, g, b;
    size_t color_id;
    
    W3CColor(const std::string& n, unsigned int hex, size_t id) 
        : name(n), hex_code(hex), color_id(id) {
        r = (hex >> 16) & 0xFF;
        g = (hex >> 8) & 0xFF;
        b = hex & 0xFF;
    }
    
    std::string to_string() const {
        std::stringstream ss;
        ss << name << " (#" << std::hex << std::setfill('0') << std::setw(6) << hex_code << ")";
        return ss.str();
    }
};

class ColorAbstractionLayer {
private:
    std::vector<W3CColor> colors;
    std::map<size_t, size_t> data_to_color_mapping; // Mapping données -> couleur
    
public:
    ColorAbstractionLayer() {
        // Initialisation avec des couleurs W3C normées
        colors.push_back(W3CColor("Red", 0xFF0000, 0));
        colors.push_back(W3CColor("Green", 0x00FF00, 1));
        colors.push_back(W3CColor("Blue", 0x0000FF, 2));
        colors.push_back(W3CColor("Yellow", 0xFFFF00, 3));
        colors.push_back(W3CColor("Cyan", 0x00FFFF, 4));
        colors.push_back(W3CColor("Magenta", 0xFF00FF, 5));
        colors.push_back(W3CColor("Orange", 0xFF8000, 6));
        colors.push_back(W3CColor("Purple", 0x800080, 7));
        colors.push_back(W3CColor("Pink", 0xFFC0CB, 8));
        colors.push_back(W3CColor("Brown", 0xA52A2A, 9));
    }
    
    // Associer une donnée à une couleur basée sur le PPCM
    size_t map_data_to_color(long long ppcm_value) {
        size_t color_idx = ppcm_value % colors.size();
        return color_idx;
    }
    
    const W3CColor& get_color(size_t idx) const {
        return colors[idx % colors.size()];
    }
    
    size_t get_num_colors() const {
        return colors.size();
    }
    
    void print_color_mapping(size_t data_id, size_t color_id) const {
        std::cout << "  Donnée[" << data_id << "] -> " 
                  << colors[color_id].to_string() << std::endl;
    }
};

// ============================================================================
// PARTIE 3 : STRUCTURE DE DONNÉES AVEC POINTEUR ET COMPTEUR
// ============================================================================

template<typename T>
struct DataWithPointer {
    T data;
    void* pointer_slot;
    size_t node_id;
    long long ppcm_value;
    long long pgcd_value;
    size_t color_id;
    double complexity;
    
    DataWithPointer(const T& d) 
        : data(d), pointer_slot(nullptr), node_id(0), 
          ppcm_value(0), pgcd_value(0), color_id(0), complexity(0.0) {}
};

// Structure de compteur pour chaque pointeur
struct PointerCounter {
    void* pointer;
    size_t counter;
    std::string entry_label;
    size_t from_stage;
    size_t to_stage;
    
    PointerCounter() : pointer(nullptr), counter(0), 
                       entry_label(""), from_stage(0), to_stage(0) {}
    
    void increment() { counter++; }
};

// Matrice de pointeurs-compteurs entre étages
class PointerMatrix {
private:
    std::vector<std::vector<PointerCounter>> matrix;
    size_t rows, cols;
    std::string stage_name;
    
public:
    PointerMatrix(size_t r, size_t c, const std::string& name) 
        : rows(r), cols(c), stage_name(name) {
        matrix.resize(rows, std::vector<PointerCounter>(cols));
        
        for (size_t i = 0; i < rows; i++) {
            for (size_t j = 0; j < cols; j++) {
                matrix[i][j].from_stage = i;
                matrix[i][j].to_stage = j;
            }
        }
    }
    
    void incrementCounter(size_t i, size_t j) {
        if (i < rows && j < cols) {
            matrix[i][j].increment();
        }
    }
    
    size_t getCounter(size_t i, size_t j) const {
        return (i < rows && j < cols) ? matrix[i][j].counter : 0;
    }
    
    int getCounterDifference(size_t i1, size_t j1, size_t i2, size_t j2) const {
        return static_cast<int>(getCounter(i1, j1)) - static_cast<int>(getCounter(i2, j2));
    }
    
    const std::vector<std::vector<PointerCounter>>& getMatrix() const {
        return matrix;
    }
    
    size_t getRows() const { return rows; }
    size_t getCols() const { return cols; }
    
    void printMatrix() const {
        std::cout << "\n=== Matrice " << stage_name << " ===" << std::endl;
        for (size_t i = 0; i < rows; i++) {
            for (size_t j = 0; j < cols; j++) {
                if (matrix[i][j].counter > 0) {
                    std::cout << "  [" << i << "][" << j << "] = " 
                              << matrix[i][j].counter << std::endl;
                }
            }
        }
    }
};

// ============================================================================
// PARTIE 4 : ALGORITHME DE MARKOV OPTIMISÉ
// ============================================================================

class MarkovBranchSelector {
private:
    std::map<std::pair<size_t, size_t>, double> transition_probabilities;
    std::map<std::pair<size_t, size_t>, size_t> transition_counts;
    std::mt19937 rng;
    double temperature;
    
    void softmax_probabilities(const std::vector<std::pair<size_t, int>>& branch_diffs,
                               size_t current_node) {
        std::vector<double> scores;
        double sum_exp = 0.0;
        
        for (const auto& pair : branch_diffs) {
            double score = std::exp(static_cast<double>(pair.second) / temperature);
            scores.push_back(score);
            sum_exp += score;
        }
        
        for (size_t i = 0; i < branch_diffs.size(); i++) {
            if (sum_exp > 0) {
                double prob = scores[i] / sum_exp;
                transition_probabilities[{current_node, branch_diffs[i].first}] = prob;
            }
        }
    }
    
public:
    MarkovBranchSelector(double temp = 5.0) : temperature(temp) {
        std::random_device rd;
        rng.seed(rd());
    }
    
    void updateProbabilities(const PointerMatrix& matrix, size_t current_node) {
        std::vector<std::pair<size_t, int>> branch_diffs;
        
        for (size_t j = 0; j < matrix.getCols(); j++) {
            if (j != current_node) {
                int diff = 0;
                
                // Calculer différence cumulée avec autres branches
                for (size_t k = 0; k < matrix.getCols(); k++) {
                    if (k != current_node && k != j) {
                        diff += matrix.getCounterDifference(current_node, j, current_node, k);
                    }
                }
                
                // Ajouter le compte de transitions précédentes
                auto key = std::make_pair(current_node, j);
                if (transition_counts.find(key) != transition_counts.end()) {
                    diff += static_cast<int>(transition_counts[key]);
                }
                
                branch_diffs.push_back({j, diff});
            }
        }
        
        softmax_probabilities(branch_diffs, current_node);
    }
    
    size_t selectNextBranch(size_t current_node, const std::vector<size_t>& available_branches) {
        if (available_branches.empty()) return current_node;
        
        std::vector<double> probabilities;
        
        for (size_t branch : available_branches) {
            auto key = std::make_pair(current_node, branch);
            double prob = 0.01; // Probabilité minimale
            
            if (transition_probabilities.find(key) != transition_probabilities.end()) {
                prob = transition_probabilities[key];
            }
            
            probabilities.push_back(prob);
        }
        
        // Normaliser
        double sum = std::accumulate(probabilities.begin(), probabilities.end(), 0.0);
        if (sum > 0) {
            for (auto& p : probabilities) {
                p /= sum;
            }
        } else {
            // Uniforme si pas de probabilités
            for (auto& p : probabilities) {
                p = 1.0 / probabilities.size();
            }
        }
        
        std::discrete_distribution<size_t> dist(probabilities.begin(), probabilities.end());
        size_t selected_idx = dist(rng);
        
        size_t selected_branch = available_branches[selected_idx];
        
        // Enregistrer la transition
        auto key = std::make_pair(current_node, selected_branch);
        transition_counts[key]++;
        
        return selected_branch;
    }
    
    void printProbabilities(size_t current_node) const {
        std::cout << "  Probabilités Markov depuis nœud " << current_node << ":" << std::endl;
        for (const auto& pair : transition_probabilities) {
            if (pair.first.first == current_node) {
                std::cout << "    -> " << pair.first.second 
                          << " : P = " << std::fixed << std::setprecision(4) 
                          << pair.second << std::endl;
            }
        }
    }
};

// ============================================================================
// PARTIE 5 : B+ TREE AVEC GUIDAGE MARKOV
// ============================================================================

template<typename T>
struct BPlusTreeNode {
    size_t node_id;
    std::vector<T> keys;
    std::vector<size_t> color_ids; // Couleurs associées aux clés
    std::vector<BPlusTreeNode*> children;
    BPlusTreeNode* next;
    bool is_leaf;
    
    static size_t next_id;
    
    BPlusTreeNode(bool leaf = true) : is_leaf(leaf), next(nullptr) {
        node_id = next_id++;
    }
};

template<typename T>
size_t BPlusTreeNode<T>::next_id = 0;

template<typename T>
class BPlusTree {
private:
    BPlusTreeNode<T>* root;
    size_t order;
    PointerMatrix* counter_matrix;
    MarkovBranchSelector* markov_selector;
    ColorAbstractionLayer* color_layer;
    
    std::vector<size_t> get_available_branches(BPlusTreeNode<T>* node) {
        std::vector<size_t> branches;
        
        if (node && !node->is_leaf) {
            for (size_t i = 0; i < node->children.size(); i++) {
                if (node->children[i]) {
                    branches.push_back(node->children[i]->node_id);
                }
            }
        }
        
        // Si pas de branches, retourner des indices virtuels
        if (branches.empty()) {
            for (size_t i = 0; i < order; i++) {
                branches.push_back(i);
            }
        }
        
        return branches;
    }
    
    BPlusTreeNode<T>* findLeafMarkov(T key, size_t color_id) {
        BPlusTreeNode<T>* current = root;
        size_t current_node_id = root->node_id;
        
        std::cout << "  [Parcours B+Tree] Recherche de: " << key 
                  << " (couleur: " << color_layer->get_color(color_id).name << ")" << std::endl;
        
        while (current && !current->is_leaf) {
            // Obtenir branches disponibles
            std::vector<size_t> branches = get_available_branches(current);
            
            // Mettre à jour probabilités Markov
            markov_selector->updateProbabilities(*counter_matrix, current_node_id);
            
            // Sélectionner branche avec Markov
            size_t next_branch_id = markov_selector->selectNextBranch(current_node_id, branches);
            
            std::cout << "    Nœud " << current_node_id << " -> Branche " << next_branch_id << std::endl;
            
            // Incrémenter compteur
            counter_matrix->incrementCounter(current_node_id % counter_matrix->getRows(), 
                                            next_branch_id % counter_matrix->getCols());
            
            // Trouver l'enfant correspondant
            bool found = false;
            for (size_t i = 0; i < current->children.size(); i++) {
                if (current->children[i] && current->children[i]->node_id == next_branch_id) {
                    current = current->children[i];
                    current_node_id = current->node_id;
                    found = true;
                    break;
                }
            }
            
            if (!found) break;
        }
        
        return current;
    }
    
public:
    BPlusTree(size_t ord, PointerMatrix* matrix, MarkovBranchSelector* selector,
              ColorAbstractionLayer* colors) 
        : order(ord), counter_matrix(matrix), markov_selector(selector), 
          color_layer(colors) {
        root = new BPlusTreeNode<T>(true);
    }
    
    void insert(T key, size_t color_id) {
        BPlusTreeNode<T>* leaf = findLeafMarkov(key, color_id);
        
        if (leaf) {
            leaf->keys.push_back(key);
            leaf->color_ids.push_back(color_id);
            std::sort(leaf->keys.begin(), leaf->keys.end());
        }
    }
    
    std::vector<std::pair<T, size_t>> getSortedDataWithColors() {
        std::vector<std::pair<T, size_t>> result;
        BPlusTreeNode<T>* current = root;
        
        while (current) {
            for (size_t i = 0; i < current->keys.size(); i++) {
                size_t color_id = (i < current->color_ids.size()) ? current->color_ids[i] : 0;
                result.push_back({current->keys[i], color_id});
            }
            current = current->next;
        }
        
        return result;
    }
};

// ============================================================================
// PARTIE 6 : ÉTAGE DE TRI AVEC DOMAINE DE COMPLEXITÉ
// ============================================================================

template<typename T>
class SortingStageWithDomain {
private:
    std::vector<DataWithPointer<T>> data;
    PointerMatrix* pointer_matrix_above; // Vers étage supérieur
    PointerMatrix* pointer_matrix_below; // Vers étage inférieur
    MarkovBranchSelector* markov_selector;
    BPlusTree<T>* btree;
    ColorAbstractionLayer* color_layer;
    
    size_t stage_id;
    std::string stage_name;
    
    // Analyse de complexité du domaine
    void analyze_domain_complexity() {
        std::cout << "\n=== Analyse de Complexité du Domaine ===" << std::endl;
        
        std::vector<long long> values;
        for (const auto& item : data) {
            values.push_back(static_cast<long long>(item.data));
        }
        
        if (values.empty()) return;
        
        // Calculer PPCM et PGCD
        long long ppcm = NumberTheory::lcm_vector(values);
        long long pgcd = NumberTheory::gcd_vector(values);
        
        std::cout << "  PPCM du domaine: " << ppcm << std::endl;
        std::cout << "  PGCD du domaine: " << pgcd << std::endl;
        
        // Calculer complexité
        double complexity = NumberTheory::compute_domain_complexity(ppcm, pgcd);
        std::cout << "  Complexité: " << std::fixed << std::setprecision(2) 
                  << complexity << std::endl;
        
        // Associer valeurs aux données
        for (auto& item : data) {
            item.ppcm_value = ppcm;
            item.pgcd_value = pgcd;
            item.complexity = complexity;
            
            // Mapper à une couleur
            item.color_id = color_layer->map_data_to_color(ppcm);
        }
    }
    
    // Construction de l'abstraction par couleurs
    void build_color_abstraction() {
        std::cout << "\n=== Construction Couche d'Abstraction (Couleurs W3C) ===" << std::endl;
        
        for (size_t i = 0; i < data.size(); i++) {
            color_layer->print_color_mapping(i, data[i].color_id);
        }
    }
    
public:
    SortingStageWithDomain(size_t id, const std::string& name, size_t matrix_size,
                          ColorAbstractionLayer* colors) 
        : stage_id(id), stage_name(name), color_layer(colors) {
        
        pointer_matrix_above = new PointerMatrix(matrix_size, matrix_size, 
                                                 name + "_to_upper");
        pointer_matrix_below = new PointerMatrix(matrix_size, matrix_size, 
                                                 name + "_to_lower");
        markov_selector = new MarkovBranchSelector(5.0);
        btree = new BPlusTree<T>(4, pointer_matrix_above, markov_selector, color_layer);
    }
    
    ~SortingStageWithDomain() {
        delete pointer_matrix_above;
        delete pointer_matrix_below;
        delete markov_selector;
        delete btree;
    }
    
    void addData(const T& item) {
        data.push_back(DataWithPointer<T>(item));
    }
    
    void processStage() {
        std::cout << "\n" << std::string(60, '=') << std::endl;
        std::cout << "ÉTAGE " << stage_id << ": " << stage_name << std::endl;
        std::cout << std::string(60, '=') << std::endl;
        
        // 1. Analyse de complexité du domaine
        analyze_domain_complexity();
        
        // 2. Construction de la couche d'abstraction par couleurs
        build_color_abstraction();
        
        // 3. Tri avec B+ Tree guidé par Markov
        std::cout << "\n=== Tri B+ Tree avec guidage Markov ===" << std::endl;
  
