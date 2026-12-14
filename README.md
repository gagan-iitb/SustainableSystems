# Sustainable Systems
Course Website for the course "Applied Algorithms for Sustainable Systems" offered at IIT Bhilai during Winter 2027

This course teaches students how to transform complex real-world challenges into clean mathematical models and develop computationally efficient algorithms to solve them. Using sustainability, intelligent design, logistics, and operations management as core application domains, students will learn to balance the trade-offs between accuracy, algorithmic complexity, and real-world constraints (e.g., compute, energy, and data limitations). The course will introduce some ancient algorithms developed by Indian mathematicians, which demonstrate their ingenuity in abstractions, problem formulations as well as solutions. It will also introduce nature-inspired algorithms which are used to solve difficult problems. 

# Learning Outcomes

On successful completion of the course, a student will be able to:
* Design original, efficient, and creative algorithmic solutions to real-world problems with constraints. 
* Build awareness about opportunities in the use of algorithms and IT technologies for social and sustainable development

# Lecture Plan
* __Problem Formulation  [MB Ch1, 2; NV Ch1, SO Ch1]__

Modeling is a necessity before any optimization process. How do we translate a specific problem statement into a mathematical formulation that allows its analysis and its resolution? In this first part, we propose modeling in the field of optimization. Then, we identify the properties of the optimization problem that are useful in the development of the theory and algorithms.
We identify the properties of the objective function which are useful in the development of theory and algorithms. A crucial part in optimization is to understand the geometry of the problem. Derivatives play a central
role in this analysis. We also identify what constitutes a good or a bad geometry for a problem.
  
* __Bounding problem complexity [MB Ch 3,4]__
Life would be easier without constraints. Or would it? In this chapter, we investigate ways to remove some of them, or even all of them. And when some remain, they need to be properly understood in order to be verified. As algorithms need to move along directions that are compatible with the constraints, such directions are characterized in various contexts. We put a special emphasis on linear constraints, which the analysis simplifies significantly.
There are those who are subject to constraints and others who impose them. We now take the point of view of the second category in order to analyze an optimization problem from a different angle.

* __Optimality Conditions [MB Ch 5,6]__
  Before developing algorithms that enable us to identify solutions to an optimization problem, we must be able to decide whether a given point is optimal or not. These optimality conditions have three key roles in the development of algorithms:
1. they provide a theoretical analysis of the problem,
2. they directly inspire ideas for algorithms,
3. they render it possible to determine a stopping criterion for iterative algorithms.
We analyze them in detail and in a gradual manner, starting with the simplest ones.

* __Algorithmic Approaches of Indian Mathematics: Kuttaka, Chakravala [GYB]__


  
* __Combinatorics and Binary Roots: Iterative algorithms and Infinite series []__

  
* __Linear Programming [MB Ch16, SO Ch2]__
We now address the description of algorithms for solving constrained optimization problems. Chapter 16 describes one of the most famous algorithms, the simplex
method for linear optimization. A version of Newton’s method for constrained problems, based on projection operators of these constraints, is described in Chapter 17.
Dikin’s method in Section 17.3 for linear optimization problems constitutes a transition towards a presentation of interior point methods (Chapter 18). 

* __Two-Stage Stochastic Linear Programs with Fixed Recourse [SO Ch3]__

  
* __Network Flows       [MB Ch 21-24]__
Our daily life is full of networks. We drive on a network of roads and highways. We receive water and electricity at home through the corresponding supply networks.
Our houses are connected to a network of sewers for the evacuation of waste water. Our computers communicate over the internet, and our wireless phones are connected
through a network of antennas. We exchange messages and pictures with our friends on social networks. We participate in professional meetings for the sake of “networking.”
Our brain is generating ideas and emotions from a network of neurons. In this book, we define a network as a mathematical object, with interesting properties that
are exploited to solve optimization problems. The analogy with “real” networks allows us to develop intuitions about these properties. But the mathematical abstraction is
also useful for applications that have nothing to do with networks in real life.

* Nature-Inspired Algorithms
* Particle Swarm Optimization, Social Intelligence

* Convex Optimization     [NV Ch3]
* Online Learning with Multiplicative Weights Update [NV Ch7]
* Markov Decision Processes

__APPLICATIONS__
** Building Insulation: https://ampl.com/mo-book/notebooks/06/building-insulation.html
* Energy Optimization: https://ampl.com/mo-book/notebooks/09/economicdispatch.html
* Shift Scheduling: https://ampl.com/mo-book/notebooks/03/shift-scheduling.html
* Maintenance Planning: https://ampl.com/mo-book/notebooks/03/maintenance-planning.html
* Energy Disptach problem: https://ampl.com/mo-book/notebooks/04/power-network.html
* Farmer's Problem: https://ampl.com/mo-book/notebooks/10/farmer.html
* Real World Shortest path: https://mobook.github.io/MO-book/notebooks/04/09-shortest-path-road-networks.html
* https://github.com/Pyomo/pyomo-gallery/wiki

# Resources
[HO] Hands-On Mathematical Optimization with Python, Krzysztof Postek, Alessandro Zocca, Joaquim A. S. Gromicho , Jeffrey C. Kantor, Cambridge University press.

[MB] Optimization: Principles and Algorithms, Michel Bierlaire, EPFL Press, distributed by CRC press. (https://transp-or.epfl.ch/optimization/book.html)
https://transp-or.epfl.ch/books/optimization/html/OptimizationPrinciplesAlgorithms2018.pdf

[NV] Convex Optimization Book by Nisheeth Vishnoi: https://convex-optimization.github.io/

[GYB] GanitaYuktiBhasa of Jyesthadeva by K V Sarma, Hindustan Book Agency

[DAA] Design and analysis of algorithms, a contemporary perspective, Sandeep Sen and Amit Kumar, Cambridge Press, 2019.

[SO] Introduction to Stochastic Programming, JR Birge, Francois Louveaux, Springer



# Software
* __PRIMARY__ https://pyomo.readthedocs.io/en/stable/
* https://ampl.com/mo-book/index.html
* https://pypi.org/project/PuLP/
* https://mobook.github.io/MO-book/intro.html
* https://apmonitor.com/wiki/index.php/Main/PythonApp
* https://flow.byu.edu/me575/ 
* https://www.edx.org/learn/math/rwth-aachen-university-mathematical-optimization-for-engineers
* https://apmonitor.com/me575/index.php/Main/BookChapters
* https://mobook.github.io/MO-book/intro.html#


# Video Tutorials

Pyomo : https://www.youtube.com/@DrKatieRIT/playlists
https://www.youtube.com/playlist?list=PLaoe2MTbJBvpFPyMMSOB-WrHofdHo3e74

# Research papers
An analytical approach to optimizing sustainable farm operations through linear reformulation
https://www.sciencedirect.com/science/article/pii/S2772662225000888

# Similar courses
1. Course from UIUC: https://courses.illinois.edu/schedule/2027/spring/ETMA/431
2. Course from IIT KGP: https://erp.iitkgp.ac.in/ERPWebServices/curricula/commonFileDownloader.jsp?fileFullPath=/DATA/ARCHIVE/SUBJECT/SYLLABUS/2009/AG60064//AG60064_1.pdf
3. Course 2 from IIT KGP: https://erp.iitkgp.ac.in/ERPWebServices/curricula/commonFileDownloader.jsp?fileFullPath=/DATA/ARCHIVE/SUBJECT/SYLLABUS/2009/AG69014//AG69014_1.pdf
4. Course from IIT Delhi: CVL7805 – Optimization Techniques in Water Resources
5. Book related to IIT Delhi's course: https://www.taylorfrancis.com/chapters/mono/10.1201/9781003478218-13/optimization-techniques-water-resources-raveendra-kumar-rai-chandra-ojha-vijay-singh








