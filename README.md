# ChemistryLab | Stoichiometry & Thermochemistry Assistant

**A Python-powered web application that automates chemical stoichiometry calculations, analyzes reaction yields, and evaluates thermochemical properties of chemical reactions.**

Overview:

ChemistryLab is an interactive chemistry assistant developed using Python and the Drafter 2.2.0 framework. The application simplifies complex stoichiometric calculations by allowing users to input balanced chemical equations, molecular masses, reactant quantities, experimental product yields, and reaction enthalpies.

Using these inputs, ChemistryLab performs a comprehensive analysis of chemical reactions, identifying limiting and excess reactants, calculating theoretical and percent yields, determining remaining reactant quantities, and evaluating the thermochemical properties of reactions.

The application was designed to connect foundational principles of general chemistry with practical computational problem-solving, drawing upon concepts from *Chemistry 2e (OpenStax), Chapter 4: Chemical Reactions and Stoichiometry.*

Key Features:

1. Automated Stoichiometric Analysis
- Accepts balanced chemical reactions containing up to two reactants and two products.
- Uses manually entered molecular masses (g/mol) and starting reactant quantities (g).
- Converts reactant masses into moles to establish available reaction quantities.
- Identifies limiting and excess reactants through balanced stoichiometric coefficients.
- Calculates the remaining mass of unreacted reactants.

2. Product Yield Calculations
- Determines the theoretical yield of each reaction product.
- Accepts experimentally harvested product quantities in grams.
- Calculates percent yield independently for each product.
- Organizes calculated and experimental values into structured result tables.

3. Thermochemical Analysis
- Accepts reaction enthalpy (ΔH) in kJ/mol of reaction as written in the balanced equation.
- Classifies reactions as exothermic, endothermic, or thermoneutral.
- Calculates the total heat flow associated with the reaction.
- Determines heat flow per mole of each product using its balanced reaction coefficient.

4. Interactive Web Interface
- Provides a multi-page interface for entering reaction information and reviewing results.
- Features dedicated sections for reaction setup, reactants, products, reaction conditions, calculations, and thermochemical analysis.
- Includes input validation to prevent invalid numerical entries and incomplete reaction configurations.
- Maintains a session-based history of previously calculated reactions.

Technical Implementation:

| Technology* | Application* |

| Python | Core application logic and mathematical calculations |

| Drafter 2.2.0 | Web application framework and page routing |

| Dataclasses | Structured storage of chemical compounds and calculation results |

| CSS | Interface styling and visual presentation |

| Unit Testing | Verification of calculation functions and application routes |

Application Architecture:

The application uses a dataclass-based architecture to organize chemical information and manage application state.

Its primary data structures include:

- **Chemical:** Stores chemical formulas, balanced coefficients, molecular masses, and reactant or harvested product quantities.
- **ReactantResult:** Stores calculated starting moles, remaining moles, remaining masses, and limiting/excess classifications.
- **ProductResult:** Stores theoretical yields, harvested quantities, percent yields, and heat flow per mole of product.
- **CalculationResult:** Consolidates the results of a completed stoichiometric and thermochemical analysis.
- **ReactionRecord:** Stores completed calculations for the application's reaction history.
- **State:** Maintains application-wide information, including reaction inputs, calculation results, and historical records.

The calculation process is decomposed into reusable helper functions to improve code organization, maintainability, and readability.

Mathematical Foundations:

ChemistryLab implements several fundamental equations from general chemistry:

**Mole Conversion**

\[
n=\frac{m}{M}
\]

Where:
- \(n\) = amount of substance (mol)
- \(m\) = mass (g)
- \(M\) = molar mass (g/mol)

**Limiting Reactant Determination**

\[
n_{\text{reaction}}=\min\left(\frac{n_i}{a_i}\right)
\]

Where:
- \(n_i\) = available moles of reactant \(i\)
- \(a_i\) = balanced coefficient of reactant \(i\)

**Theoretical Yield**

\[
m_{\text{theoretical}}=n_{\text{reaction}}b_iM_i
\]

Where \(b_i\) is the balanced coefficient of the product.

**Percent Yield**

\[
\%\text{Yield}=
\frac{m_{\text{actual}}}{m_{\text{theoretical}}}
\times100
\]

**Remaining Reactant Mass**

\[
m_{\text{remaining}}=
(n_{\text{initial}}-n_{\text{consumed}})M
\]

**Total Reaction Heat**

\[
q=\Delta H \times n_{\text{reaction}}
\]

**Heat per Mole of Product**

\[
\Delta H_{\text{product}}=
\frac{\Delta H_{\text{reaction}}}{b_i}
\]

Software Engineering Concepts Demonstrated:

- Object-oriented programming through Python dataclasses.
- State management across multiple application routes.
- Modular programming and functional decomposition.
- Input validation and conditional logic.
- Iteration over collections of class instances.
- Mathematical computation and numerical precision.
- Unit testing and verification of application behavior.
- Separation of user-interface components from calculation logic.

Project Scope and Assumptions:

To maintain a focused and understandable application architecture, ChemistryLab operates under the following constraints:

- Supports a maximum of two reactants and two products.
- Requires users to enter balanced chemical equations and their corresponding stoichiometric coefficients.
- Requires molecular masses to be supplied manually in g/mol.
- Assumes reaction enthalpy is provided in kJ/mol of reaction as written.
- Calculates theoretical yields based on the limiting reactant.
- Assumes the entered harvested product quantities correspond to the reaction being analyzed.

The application is designed as an educational computational tool and does not independently verify chemical equation balancing or molecular formulas.


## Author's notes

Developed as a Python final project to explore the intersection of computational problem-solving, general chemistry, and interactive web application development. Used as a tool for chemistry experience, knowledge, and studying.

**Core Technologies:** Python | Drafter 2.2.0 | Dataclasses | CSS | Unit Testing

Video describing the website:
https://drive.google.com/drive/folders/1VjWCdeRqvd_QCHbZzZ90Avn3p-KZWocp 
