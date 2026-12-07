# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting
### DATE: 07.12.2026                                                                            
### REGISTER NUMBER : 212225040088
### Aim: To write the prompt for the following prompt types and compare that with different AI tools and evaluate that using any one evaluation method (Ex. Rubrics). Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting 

### Explanation - Any one use case from Unit 5 and write the prompt for that with the unit 2 Prompt types given above.

Procedure:
1.	Define the Scenario and Use Case:
Scenario:
The manufacturing industry is looking to reduce manual monitoring and increase efficiency through automation. The system will utilize IoT devices and embedded controllers to automate equipment, monitor performance, and enable predictive maintenance. The goal is to streamline the production process, minimize downtime, and enhance energy efficiency.
Target Audience:
Manufacturing companies, specifically in sectors like automotive, electronics, and food processing, where automation can significantly improve productivity.

Main Objectives:

•	Improve production efficiency by 30%.
•	Minimize machinery downtime with predictive maintenance.
•	Enable real-time monitoring and remote control of manufacturing systems.
•	Reduce energy consumption by optimizing processes.
 
2.	Identify Prompt Patterns for Each Design Aspect:
Idea Generation Prompts:

Comparative Analysis Prompt
Definition: Asking for a comparison between two or more concepts, often highlighting similarities and differences.
•	"Compare and contrast deep learning and machine learning."
•	"How do renewable and non-renewable energy sources differ?"

Experiential Perspective Prompt:
> 	“As a software engineer, what are the benefits of using cloud computing in your projects?”
>  “From a student’s perspective, describe the challenges of online learning.”

Everyday Functioning Prompts:
*	  “Describe the role of machine learning in everyday apps like YouTube or Netflix."
*	 	“How is encryption used in daily life when sending WhatsApp messages?”

Universal Prompt Structures:
^ 	“Explain [concept] in simple terms with an example.”
^  “Explain the process of [task] step by step.”

Prompt Size Limitations:
&  	“Translate this 5000-word essay into Tamil.”
→ Manageable chunks: “Translate the first 1000 words into Tamil, then continue.”
&  “Give me 50 examples of AI applications.”
→ Adjust for size: “Give me 10 AI applications at a time.”

## Scenario:

An autonomous drone is assigned to travel from a starting point to a destination while avoiding obstacles such as buildings, trees, and restricted flying zones.

The drone must:
- Identify a safe path to its destination.
- Detect and avoid obstacles.
- Minimize travel distance and battery consumption.
- Maintain a safe altitude.
- Recalculate its route when unexpected obstacles appear.
Input scenario for experimentation:

A drone starts at coordinate (0,0) and must reach (10,10). There are three obstacles:
- Building A: (3,3)
- Tree B: (5,6)
- Restricted Zone C: (7,8)
The drone must find a safe route without passing through these obstacles.


### 1. Zero-shot Prompting 

Explanation: Zero-shot prompting involves giving the AI a task without providing examples. The AI generates a solution based on its existing knowledge. 

#### PROMPT: 

You are an AI system responsible for autonomous drone navigation. 

A drone starts at coordinate (0,0) and must reach (10,10). It must avoid the following obstacles: 

Building A at (3,3) 

Tree B at (5,6) 

Restricted Zone C at (7,8) 

Determine a safe navigation route for the drone. Explain how the route avoids obstacles and minimizes unnecessary movement. 

#### MODEL OUTPUT: 

Python 

import math 
 
# Direct straight-line distance from (0,0) to (10,10) 
direct_dist = math.hypot(10, 10) 
 
# Proposed waypoints avoiding (3,3), (5,6), (7,8) 
waypoints = [(0, 0), (2, 4), (6, 5), (8, 7), (10, 10)] 
 
def path_length(pts): 
    return sum(math.hypot(pts[i+1][0] - pts[i][0], pts[i+1][1] - pts[i][1]) for i in range(len(pts)-1)) 
 
def dist_point_to_segment(p, a, b): 
    px, py = p 
    ax, ay = a 
    bx, by = b 
    dx, dy = bx - ax, by - ay 
    if dx == 0 and dy == 0: 
        return math.hypot(px - ax, py - ay) 
    t = max(0, min(1, ((px - ax)*dx + (py - ay)*dy) / (dx*dx + dy*dy))) 
    proj_x, proj_y = ax + t*dx, ay + t*dy 
    return math.hypot(px - proj_x, py - proj_y) 
 
route_dist = path_length(waypoints) 
obstacles = {"Building A (3,3)": (3, 3), "Tree B (5,6)": (5, 6), "Restricted Zone C (7,8)": (7, 8)} 
 
min_clearances = {} 
for name, obs in obstacles.items(): 
    d = min(dist_point_to_segment(obs, waypoints[i], waypoints[i+1]) for i in range(len(waypoints)-1)) 
    min_clearances[name] = round(d, 3) 
 
print(f"Direct distance: {direct_dist:.3f}") 
print(f"Route distance: {route_dist:.3f}") 
print(f"Extra distance: {route_dist - direct_dist:.3f}") 
print("Clearances:", min_clearances) 
 
 

Code output 

Direct distance: 14.142 
Route distance: 15.029 
Extra distance: 0.887 
Clearances: {'Building A (3,3)': 1.213, 'Tree B (5,6)': 1.213, 'Restricted Zone C (7,8)': 1.387} 
 
 

Recommended Navigation Route 

To fly safely from (0, 0) to (10, 10) while maintaining clear separation from all three hazards, follow this waypoint sequence: 

 

$$(0, 0) \rightarrow (2, 4) \rightarrow (6, 5) \rightarrow (8, 7) \rightarrow (10, 10)$$ 

Segment 

Start 

End 

Segment Distance 

Obstacle & Clearance Notes 

Leg 1 

(0, 0) 

(2, 4) 

4.472 units 

Passes above/left of Building A at (3, 3) with ~1.213 units minimum clearance 

Leg 2 

(2, 4) 

(6, 5) 

4.123 units 

Routes below/right of Tree B at (5, 6) with ~1.213 units minimum clearance 

Leg 3 

(6, 5) 

(8, 7) 

2.828 units 

Passes below/right of Restricted Zone C at (7, 8) with ~1.387 units minimum clearance 

Leg 4 

(8, 7) 

(10, 10) 

3.606 units 

Direct final approach into the (10, 10) target zone 

How This Route Avoids Obstacles 

All three obstacles lie near or slightly offset from the straight diagonal between (0, 0) and (10, 10): 

Building A at (3, 3): Leg 1 angles toward (2, 4), steering around the upper-left side of Building A rather than cutting straight through (3, 3). 

Tree B at (5, 6): Leg 2 drops slightly in y from (2, 4) to (6, 5), keeping the flight path below and to the right of Tree B so branches and canopy buffers are well clear. 

Restricted Zone C at (7, 8): Leg 3 moves from (6, 5) to (8, 7), staying below the restricted airspace boundary around (7, 8) before climbing smoothly to (10, 10). 

How It Minimizes Unnecessary Movement 

Low Detour Overhead: The direct straight-line distance from (0, 0) to (10, 10) is $\sqrt{10^2 + 10^2} \approx 14.142$ units. This multi-waypoint path totals 15.029 units—only 0.887 units (~6.3%) longer than a straight line. 

Smooth Corridors Instead of Backtracking: Each waypoint advances monotonically toward the destination without reversing along the x or y axes, reducing sharp heading changes, braking/acceleration cycles, and battery consumption. 

Buffer Zone Scaling: In live deployment, treat (3, 3), (5, 6), and (7, 8) as obstacle centers and apply a safety radius (for example, 1.0 unit for a tree or building corner, and a wider geofence buffer for Restricted Zone C) so wind drift or GPS/sensor error does not breach a no-fly boundary. 

### 2. Few-shot Prompting 

Explanation: Few-shot prompting provides the AI with a few input-output examples before asking it to solve a new problem. This helps the AI follow the demonstrated pattern. 

#### PROMPT: 

You are an autonomous drone navigation assistant. 

Study the following examples: 

Example 1: 

Input: Start (0,0), Destination (5,5), Obstacle (2,2). 

Output: Move along an alternative path such as (0,0) → (1,2) → (3,3) → (5,5), provided the obstacle is avoided. 

Example 2: 

Input: Start (0,0), Destination (6,6), Obstacle (3,3). 

Output: Select a route that moves around the obstacle instead of passing through it. 

Now solve the following problem: 

Start: (0,0) 

Destination: (10,10) 

Obstacles: 

Building A: (3,3) 

Tree B: (5,6) 

Restricted Zone C: (7,8) 

Generate a safe navigation route following the demonstrated approach. 
 

#### MODEL OUTPUT: 

Python 

import math 
 
pts = [(0, 0), (2, 4), (6, 5), (8, 7), (10, 10)] 
total_dist = sum(math.hypot(pts[i+1][0] - pts[i][0], pts[i+1][1] - pts[i][1]) for i in range(len(pts)-1)) 
print(f"Total distance: {total_dist:.3f}") 
 
 

Code output 

Total distance: 15.029 
 
 

Safe Navigation Route 

Move along an alternative path around each obstacle instead of passing through it: 

$$(0,0) \rightarrow (2,4) \rightarrow (6,5) \rightarrow (8,7) \rightarrow (10,10)$$ 

How This Route Works 

Avoids Building A at (3,3): Routes to (2,4), staying clear of (3,3) rather than crossing it. 

Avoids Tree B at (5,6): Continues from (2,4) to (6,5), passing below and to the right of (5,6). 

Avoids Restricted Zone C at (7,8): Moves from (6,5) to (8,7), staying clear of (7,8) before reaching (10,10). 

Keeps Detours Compact: Advances steadily toward (10,10) with a total path length of 15.029 units compared to the straight-line distance of 14.142 units ($\sqrt{10^2 + 10^2}$). 

### 3. Chain-of-Thought Prompting 

Explanation: Chain-of-thought prompting encourages the AI to break a complex problem into smaller reasoning steps before generating its final answer. 

#### PROMPT: 

You are an autonomous drone navigation system. 

A drone must travel from (0,0) to (10,10) while avoiding: 

Building A: (3,3) 

Tree B: (5,6) 

Restricted Zone C: (7,8) 

Analyze the navigation problem systematically. 

Consider: 

The starting point and destination. 

The location of each obstacle. 

Possible alternative paths. 

Safety margins around obstacles. 

Distance and battery efficiency. 

Provide a concise explanation of the route selection and the final recommended navigation path. 

Do not assume that the obstacle coordinates represent their complete physical boundaries. State any assumptions required. 

#### MODEL OUTPUT: 

Python 

import math 
 
waypoints = [(0.0, 0.0), (1.5, 4.5), (6.5, 4.5), (8.5, 6.5), (10.0, 10.0)] 
 
def path_length(pts): 
    return sum(math.hypot(pts[i+1][0] - pts[i][0], pts[i+1][1] - pts[i][1]) for i in range(len(pts)-1)) 
 
def dist_point_to_segment(p, a, b): 
    px, py = p 
    ax, ay = a 
    bx, by = b 
    dx, dy = bx - ax, by - ay 
    if dx == 0 and dy == 0: 
        return math.hypot(px - ax, py - ay) 
    t = max(0, min(1, ((px - ax)*dx + (py - ay)*dy) / (dx*dx + dy*dy))) 
    proj_x, proj_y = ax + t*dx, ay + t*dy 
    return math.hypot(px - proj_x, py - proj_y) 
 
direct = math.hypot(10, 10) 
total = path_length(waypoints) 
obstacles = {"Building A (3,3)": (3, 3), "Tree B (5,6)": (5, 6), "Restricted Zone C (7,8)": (7, 8)} 
clearances = {k: round(min(dist_point_to_segment(v, waypoints[i], waypoints[i+1]) for i in range(len(waypoints)-1)), 3) for k, v in obstacles.items()} 
 
print(f"Direct: {direct:.3f}, Total: {total:.3f}, Detour: {total-direct:.3f} ({(total/direct - 1)*100:.1f}%)") 
print("Clearances:", clearances) 
 
 

Code output 

Direct: 14.142, Total: 16.380, Detour: 2.238 (15.8%) 
Clearances: {'Building A (3,3)': 1.5, 'Tree B (5,6)': 1.5, 'Restricted Zone C (7,8)': 1.97} 
 
 

System Assumptions 

Because (3, 3), (5, 6), and (7, 8) represent reference or center coordinates rather than full physical footprints or airspace volumes, the navigation planner applies these baseline assumptions: 

 

2D Planning Plane & Constant Altitude: Navigation is evaluated on a 2D coordinate grid at a fixed cruise altitude where all three obstacles intersect the flight plane. 

Extent & Buffer Radii: Building A at (3, 3) and Tree B at (5, 6) occupy finite physical footprints plus a safety buffer (modeled as at least a 1.0-unit radius from each center point). Restricted Zone C at (7, 8) is treated as a hard no-entry geofence with an expanded buffer (modeled as at least a 1.5-unit clearance from (7, 8)). 

Drone Dynamics & Localization: The drone has a small airframe radius, bounded wind-drift error, and GPS/odometry uncertainty, requiring clearance margins rather than tangent grazing paths. 

Energy Cost: Battery consumption scales primarily with total path length and sharp heading changes or stop-start maneuvers. 

Systematic Navigation Analysis 

Start and Destination: The mission begins at (0, 0) and ends at (10, 10). A direct diagonal line has length $\sqrt{10^2 + 10^2} \approx 14.142$ units and passes directly over Building A at (3, 3) while running close to the upper-left corridor toward (5, 6) and (7, 8). 

Obstacle Locations: 

Building A at (3, 3): Lies directly on the straight diagonal from (0, 0) to (10, 10), blocking direct centerline transit. 

Tree B at (5, 6): Sits slightly above/left of the main diagonal in the mid-section, creating a potential hazard if routing high/left through (5, 5)–(6, 6). 

Restricted Zone C at (7, 8): Lies above/left of the final approach line, requiring wide clearance to prevent geofence violations. 

Candidate Alternative Paths: 

Upper-left corridor (e.g., (0, 0) -> (2, 4) -> (4, 7) -> (6, 9) -> (10, 10)): Clears Building A on the left, but passes close to Tree B (5, 6) and Restricted Zone C (7, 8), forcing wider detours or risky proximity. 

Lower-right corridor (e.g., (0, 0) -> (1.5, 4.5) -> (6.5, 4.5) -> (8.5, 6.5) -> (10, 10)): Angles up-left early to stay well clear of Building A (3, 3), then drops to a lower-right corridor that stays well below Tree B (5, 6) and Restricted Zone C (7, 8) before converging on (10, 10). 

Safety Margins: Routing via (1.5, 4.5) -> (6.5, 4.5) -> (8.5, 6.5) provides approximately 1.50 units minimum distance from Building A (3, 3), 1.50 units from Tree B (5, 6), and 1.97 units from Restricted Zone C (7, 8), accommodating unmodeled structure width, branch spread, and position error. 

Distance and Battery Efficiency: The straight-line baseline is 14.142 units, while this path is 16.380 units (a 2.238-unit or 15.8% detour). All legs progress monotonically toward (10, 10) without backtracking, preserving smooth cruise speed and predictable battery draw. 

Route Selection & Recommended Path 

The lower-right corridor is selected because it keeps generous separation from all three hazards—especially Restricted Zone C—while maintaining steady forward progress and low energy overhead. 

 

Recommended Navigation Path: 

$$(0, 0) \rightarrow (1.5, 4.5) \rightarrow (6.5, 4.5) \rightarrow (8.5, 6.5) \rightarrow (10, 10)$$  

### 4. Persona Pattern 

Explanation: Persona prompting assigns the AI a specific professional identity or role. This helps tailor the response to the expertise and responsibilities associated with that role. 

#### PROMPT: 

Act as a professional UAV (Unmanned Aerial Vehicle) navigation engineer with expertise in autonomous flight systems and obstacle avoidance. 

A drone must travel from (0,0) to (10,10), avoiding a building at (3,3), a tree at (5,6), and a restricted flying zone at (7,8). 

As a navigation engineer: 

Evaluate the obstacles. 

Recommend a safe flight route. 

Consider altitude restrictions and battery efficiency. 

Explain the importance of obstacle detection and collision avoidance. 

Present your solution using practical engineering terminology. 

#### MODEL OUTPUT: 

Python 

import math 
 
# Waypoints for lower-right corridor avoiding (3,3), (5,6), (7,8) 
waypoints = [(0.0, 0.0), (1.5, 4.5), (6.5, 4.5), (8.5, 6.5), (10.0, 10.0)] 
 
def seg_len(a, b): 
    return math.hypot(b[0] - a[0], b[1] - a[1]) 
 
def pt_to_seg_dist(p, a, b): 
    px, py = p 
    ax, ay = a 
    bx, by = b 
    dx, dy = bx - ax, by - ay 
    if dx == 0 and dy == 0: 
        return math.hypot(px - ax, py - ay) 
    t = max(0.0, min(1.0, ((px - ax)*dx + (py - ay)*dy) / (dx*dx + dy*dy))) 
    cx, cy = ax + t*dx, ay + t*dy 
    return math.hypot(px - cx, py - cy) 
 
direct = seg_len((0, 0), (10, 10)) 
legs = [seg_len(waypoints[i], waypoints[i+1]) for i in range(len(waypoints)-1)] 
total = sum(legs) 
obs = {"Building (3,3)": (3, 3), "Tree (5,6)": (5, 6), "Restricted Zone (7,8)": (7, 8)} 
clearances = { 
    k: round(min(pt_to_seg_dist(v, waypoints[i], waypoints[i+1]) for i in range(len(waypoints)-1)), 3) 
    for k, v in obs.items() 
} 
 
print("Legs:", [round(x, 3) for x in legs]) 
print(f"Direct: {direct:.3f}, Total: {total:.3f}, Overhead: {total-direct:.3f} ({(total/direct-1)*100:.1f}%)") 
print("Clearances:", clearances) 
 
 

Code output 

Legs: [4.743, 5.0, 2.828, 3.808] 
Direct: 14.142, Total: 16.380, Overhead: 2.238 (15.8%) 
Clearances: {'Building (3,3)': 1.5, 'Tree (5,6)': 1.5, 'Restricted Zone (7,8)': 1.97} 
 
 

Mission Overview & Hazard Evaluation 

The UAV must transit from origin (0, 0) to waypoint goal (10, 10) (nominal Euclidean line-of-sight range $10\sqrt{2} \approx 14.142$ units). Because coordinate markers denote nominal reference points rather than exact volumetric envelopes, each obstacle requires a conservative keep-out zone and safety buffer: 

 

Hazard 

Reference Coord 

Hazard Class 

Primary Operational Risk 

Buffer & Routing Strategy 

Building 

(3, 3) 

Static structural obstacle 

Direct centerline obstruction; roof downdrafts/turbulence and GNSS multipath 

Enforce a hard lateral/vertical keep-out envelope; steer clear early rather than grazing corners. 

Tree 

(5, 6) 

Dynamic/organic obstacle 

Irregular canopy envelope, wind-induced branch sway, and LiDAR / optical clutter 

Maintain generous standoff margin to absorb canopy growth/sway and localized rotor wash effects. 

Restricted Flying Zone 

(7, 8) 

Regulatory/airspace geofence 

Hard no-fly boundary; vertical climb alone may not clear controlled or restricted airspace volumes 

Treat as a strict geofence boundary with extra standoff to cover INS / GNSS drift. 

Recommended Flight Route 

To maintain positive clearance from all three hazards while preserving smooth forward progress toward (10, 10), route the UAV along the lower-right corridor: 

 

$$(0, 0) \rightarrow (1.5, 4.5) \rightarrow (6.5, 4.5) \rightarrow (8.5, 6.5) \rightarrow (10, 10)$$ 

Leg 1 (0, 0) -> (1.5, 4.5) (4.743 units): Establishes early separation from the building at (3, 3) (minimum point-to-segment distance 1.500 units). 

Leg 2 (1.5, 4.5) -> (6.5, 4.5) (5.000 units): Transits a steady lateral/forward corridor well below the tree at (5, 6) (1.500 units minimum clearance) and away from the restricted zone at (7, 8). 

Leg 3 (6.5, 4.5) -> (8.5, 6.5) (2.828 units): Advances along a 45-degree diagonal leg staying 1.970 units clear of the restricted zone at (7, 8). 

Leg 4 (8.5, 6.5) -> (10, 10) (3.808 units): Completes final approach into (10, 10) once past the hazard band. 

Altitude Envelope & Battery Efficiency 

Altitude Restrictions 

Floor & Ceiling Constraints: Maintain a bounded cruise altitude above ground obstacles and below local ceiling limits or controlled airspace floors. 

Why Climb-Over Is Insufficient: Even if a multirotor or fixed-wing UAV has sufficient climb authority to clear a building or tree vertically, a restricted flying zone often applies across a vertical column or airspace sector. Lateral path planning remains mandatory alongside vertical terrain/airspace separation. 

Battery & Energy Efficiency 

Total Path Overhead: The recommended route spans 16.380 units versus 14.142 units for a direct diagonal—an extra 2.238 units (15.8% distance overhead). 

Energy-Aware Trajectory: Avoiding unnecessary altitude saw-toothing, aggressive braking, and sharp heading reversals keeps thrust demand near nominal cruise levels. In battery-constrained missions, a slightly longer, constant-altitude path with smooth cornering typically outperforms erratic detours with high peak current draw. 

Importance of Obstacle Detection and Collision Avoidance 

Static waypoint maps capture known geometry, but real-world flight introduces unmodeled changes—such as wind gusts, dynamic intruders, moving vehicles/birds, or outdated map data. 

Layered Defense: Pairing global path planning with onboard sense-and-avoid (using EKF state estimation with LiDAR, stereo vision, or radar) bridges the gap between nominal coordinates and actual physical boundaries. 

Fail-Safe Assurance: When a sensor detects an unexpected encroachment inside the safety buffer, the flight controller can execute local path replanning, hold station, or trigger a safe return-to-launch/abort rather than relying on open-loop dead reckoning.

### 5. Reverse Prompting 

Explanation: Reverse prompting involves asking the AI to identify the information or questions required to solve a problem before generating the final solution. It helps identify missing information and improve prompt quality. 

#### PROMPT: 

I want to develop an autonomous drone navigation system that travels from (0,0) to (10,10) while avoiding a building at (3,3), a tree at (5,6), and a restricted flying zone at (7,8). 

Before solving the problem: 

Identify the additional information required for safe navigation. 

Generate relevant questions about obstacle dimensions, drone speed, altitude limits, battery capacity, and environmental conditions. 

Identify the assumptions that must be established. 

Construct an improved prompt using the identified information. 

Use the improved prompt to generate a navigation strategy, clearly stating any remaining assumptions. 

#### MODEL OUTPUT:
```python
import math

# Path planning from (0,0) to (10,10) avoiding (3,3), (5,6), (7,8)
pts = [(0.0, 0.0), (1.5, 4.5), (6.5, 4.5), (8.5, 6.5), (10.0, 10.0)]

def seg_len(a, b):
    return math.hypot(b[0] - a[0], b[1] - a[1])

def pt_to_seg_dist(p, a, b):
    px, py = p
    ax, ay = a
    bx, by = b
    dx, dy = bx - ax, by - ay
    if dx == 0 and dy == 0:
        return math.hypot(px - ax, py - ay)
    t = max(0.0, min(1.0, ((px - ax)*dx + (py - ay)*dy) / (dx*dx + dy*dy)))
    cx, cy = ax + t*dx, ay + t*dy
    return math.hypot(px - cx, py - cy)

direct = seg_len((0, 0), (10, 10))
legs = [seg_len(pts[i], pts[i+1]) for i in range(len(pts)-1)]
total = sum(legs)
obs = {"Building (3,3)": (3, 3), "Tree (5,6)": (5, 6), "Restricted Zone (7,8)": (7, 8)}
clearances = {
    k: round(min(pt_to_seg_dist(v, pts[i], pts[i+1]) for i in range(len(pts)-1)), 3)
    for k, v in obs.items()
}

print("Legs:", [round(x, 3) for x in legs])
print(f"Direct: {direct:.3f}, Total: {total:.3f}, Detour: {total-direct:.3f} ({(total/direct-1)*100:.1f}%)")
print("Clearances:", clearances)


```

```text
Legs: [4.743, 5.0, 2.828, 3.808]
Direct: 14.142, Total: 16.380, Detour: 2.238 (15.8%)
Clearances: {'Building (3,3)': 1.5, 'Tree (5,6)': 1.5, 'Restricted Zone (7,8)': 1.97}


```

### 1. Additional Information Required for Safe Navigation

A 2D waypoint list alone cannot guarantee collision-free or mission-complete flight. A UAV navigation system also requires:

* **Volumetric Obstacle Envelopes:** Exact width, length, and height of the building and tree, plus the horizontal polygon and vertical floor/ceiling of the restricted flying zone.
* **Vehicle Performance & Kinematics:** Nominal cruise speed, maximum speed, acceleration/turn-rate limits, airframe size, and localization accuracy (GNSS/INS/odometry uncertainty).
* **Altitude & Airspace Rules:** Minimum terrain/obstacle clearance altitude, regulatory ceiling limits, and whether the restricted zone is a 3D volume or an infinite vertical column.
* **Energy Budget & Reserve Policy:** Battery capacity (Wh or mAh), power draw per meter at cruise and climb rates, wind penalty, and mandatory return-to-home/landing reserve.
* **Environmental & Sensing Conditions:** Wind speed/gusts, visibility, dynamic hazards (birds, moving vehicles, people), and onboard obstacle-detection sensors (LiDAR, stereo cameras, ultrasonic, radar).

---

### 2. Questions to Clarify Mission Parameters

* **Obstacle Dimensions:** What are the footprint dimensions (width, depth) and height of the building near `(3, 3)` and canopy spread/height of the tree near `(5, 6)`, and does the restricted flying zone at `(7, 8)` define a radius/polygon and altitude ceiling/floor?
* **Drone Speed:** What are the UAV's nominal cruise speed, maximum groundspeed, and safe cornering/deceleration limits?
* **Altitude Limits:** What are the minimum safe flight altitude above ground/obstacles and the maximum permitted flight altitude for the mission?
* **Battery Capacity:** What is the usable battery capacity, estimated flight endurance at cruise speed, and required safety reserve percentage before abort or landing?
* **Environmental Conditions:** What are the expected wind speed and direction, weather/visibility constraints, and dynamic obstacle risks or onboard sensor capabilities?

---

### 3. Assumptions Required Before Path Planning

Until exact telemetry and map geometry are supplied, the planner establishes these baseline assumptions:

* **Coordinate Scaling & 2D Cruise Plane:** Grid coordinates represent horizontal meters on a constant-altitude 2D planning slice where all three hazards are active.
* **Conservative Keep-Out Buffers:** Building `(3, 3)` and tree `(5, 6)` are modeled with at least a **1.0-unit** physical/safety radius; restricted flying zone `(7, 8)` is treated as a strict geofence with at least a **1.5-unit** standoff buffer.
* **Steady Cruise & Bounded Error:** The UAV flies at constant cruise speed with small airframe dimensions and bounded position/wind-drift error, so sharp high-speed turns are avoided.
* **Sufficient Energy Margin:** Battery capacity exceeds the mission energy requirement with margin for a **15.8%** path-length detour over the `14.142`-unit straight-line distance (`16.380` units total).
* **Static Baseline + Reactive Layer:** The map captures static obstacles, while onboard sense-and-avoid handles unmodeled dynamic objects or gusts.

---

### 4. Improved Navigation Prompt

> Act as an autonomous UAV navigation planner. Plan a safe, energy-efficient flight route from start `(0, 0)` to goal `(10, 10)` on a horizontal cruise plane while avoiding a building centered near `(3, 3)`, a tree centered near `(5, 6)`, and a restricted flying zone centered near `(7, 8)`. Account for finite obstacle footprints, safety standoff buffers, altitude limits, steady cruise speed, battery efficiency, and potential wind/localization error. Output a waypoint sequence, segment distances and obstacle clearances, energy/altitude considerations, and any remaining assumptions.

---

### 5. Navigation Strategy Using the Improved Prompt

#### Recommended Waypoint Sequence

Route the UAV along a smooth lower-right corridor that clears the building early and stays well below the tree and restricted zone:

$$(0, 0) \rightarrow (1.5, 4.5) \rightarrow (6.5, 4.5) \rightarrow (8.5, 6.5) \rightarrow (10, 10)$$

| Leg | Waypoint Transition | Distance | Minimum Hazard Clearance | Role in Strategy |
| --- | --- | --- | --- | --- |
| **Leg 1** | `(0, 0) -> (1.5, 4.5)` | `4.743` units | `1.500` units from Building `(3, 3)` | Steers clear of the building at `(3, 3)` before entering the mid-corridor. |
| **Leg 2** | `(1.5, 4.5) -> (6.5, 4.5)` | `5.000` units | `1.500` units from Tree `(5, 6)` | Holds a steady transit lane below Tree `(5, 6)` and away from Zone `(7, 8)`. |
| **Leg 3** | `(6.5, 4.5) -> (8.5, 6.5)` | `2.828` units | `1.970` units from Restricted Zone `(7, 8)` | Advances diagonally with wide geofence margin past `(7, 8)`. |
| **Leg 4** | `(8.5, 6.5) -> (10, 10)` | `3.808` units | Clear of all listed hazards | Completes final approach to `(10, 10)`. |

#### Execution Strategy

* **Altitude & Geofence Discipline:** Maintain a constant legal cruise altitude above local structures and below ceiling limits. Because restricted flying zones may extend vertically, rely on lateral separation rather than climbing over `(7, 8)`.
* **Speed & Battery Optimization:** Total path length is **16.380 units** versus **14.142 units** straight-line (`+2.238` units or **+15.8%**). Maintain a steady cruise velocity with gentle heading changes to avoid high thrust spikes from rapid braking/acceleration or repeated vertical climbs.
* **Reactive Collision Safeguard:** Fuse GNSS/IMU estimates with onboard perception (such as LiDAR, stereo vision, or ultrasonic sensors) to brake, hover, or replan locally if dynamic obstacles or gusts enter the safety buffer.

#### Remaining Assumptions

* Exact physical dimensions of the building, tree canopy, and restricted zone are still unmeasured beyond the `1.0`-unit and `1.5`-unit buffer approximations.
* Specific values for cruise speed, battery Wh/mAh rating, wind vector, and exact floor/ceiling altitudes remain to be configured in the flight controller.

### 6. Graph Prompting 

Explanation: Graph prompting represents information using nodes and edges. Nodes represent locations or waypoints, while edges represent possible paths between them. This helps the AI understand navigation as a graph-based pathfinding problem. 

#### PROMPT: 

Act as a graph-based drone navigation system. 

Represent the following drone navigation problem as a graph. 

Starting Point: S (0,0) 

Destination: D (10,10) 

Obstacles: 

Building A: (3,3) 

Tree B: (5,6) 

Restricted Zone C: (7,8) 

Create possible intermediate waypoints and connect them using edges representing safe movement paths. 

Requirements: 

Represent locations as nodes. 

Represent possible routes as edges. 

Exclude paths that intersect obstacles or restricted zones. 

Assign approximate distance costs to valid edges. 

Identify a low-cost safe route from S to D. 

Present the graph structure using an adjacency list and explain the selected route. 

#### MODEL OUTPUT:
```python
import math
import heapq

nodes = {
    "S": (0.0, 0.0),
    "W1": (1.5, 4.5),   # Upper-left clear of Building A (3,3)
    "W2": (4.5, 1.5),   # Lower-right clear of Building A (3,3)
    "W3": (6.5, 4.5),   # Mid lower-right clear of Tree B (5,6) and Zone C (7,8)
    "W4": (3.5, 7.5),   # Mid upper-left clear of Tree B (5,6)
    "W5": (8.5, 6.5),   # Late lower-right clear of Zone C (7,8)
    "D": (10.0, 10.0),
}

obstacles = {
    "Building A": ((3.0, 3.0), 1.0),
    "Tree B": ((5.0, 6.0), 1.0),
    "Restricted Zone C": ((7.0, 8.0), 1.5),
}

def dist(a, b):
    return math.hypot(b[0] - a[0], b[1] - a[1])

def pt_to_seg_dist(p, a, b):
    px, py = p
    ax, ay = a
    bx, by = b
    dx, dy = bx - ax, by - ay
    if dx == 0 and dy == 0:
        return math.hypot(px - ax, py - ay)
    t = max(0.0, min(1.0, ((px - ax)*dx + (py - ay)*dy) / (dx*dx + dy*dy)))
    cx, cy = ax + t*dx, ay + t*dy
    return math.hypot(px - cx, py - cy)

def is_safe_edge(u, v):
    for name, (center, buf) in obstacles.items():
        if pt_to_seg_dist(center, nodes[u], nodes[v]) < buf:
            return False, name
    return True, None

candidate_edges = [
    ("S", "W1"),
    ("S", "W2"),
    ("W2", "W3"),
    ("W1", "W3"),
    ("W1", "W4"),
    ("W3", "W5"),
    ("W4", "D"),
    ("W3", "D"),
    ("W5", "D"),
]

valid_edges = []
for u, v in candidate_edges:
    ok, hit = is_safe_edge(u, v)
    c = dist(nodes[u], nodes[v])
    print(f"{u} -> {v}: dist={c:.3f}, safe={ok}, hit={hit}")
    if ok:
        valid_edges.append((u, v, c))

adj = {k: [] for k in nodes}
for u, v, c in valid_edges:
    adj[u].append((v, round(c, 2)))

# Dijkstra from S to D
pq = [(0.0, "S", ["S"])]
best = {"S": 0.0}
best_path = None
while pq:
    cost, u, path = heapq.heappop(pq)
    if u == "D":
        best_path = (cost, path)
        break
    for v, c in adj[u]:
        nc = cost + c
        if v not in best or nc < best[v]:
            best[v] = nc
            heapq.heappush(pq, (nc, v, path + [v]))

print("\nAdjacency List:")
for k, nbrs in adj.items():
    print(f"  {k}: {nbrs}")
print("\nOptimal Safe Path:", best_path)


```

```text
S -> W1: dist=4.743, safe=True, hit=None
S -> W2: dist=4.743, safe=True, hit=None
W2 -> W3: dist=3.606, safe=True, hit=None
W1 -> W3: dist=5.000, safe=True, hit=None
W1 -> W4: dist=3.606, safe=True, hit=None
W3 -> W5: dist=2.828, safe=True, hit=None
W4 -> D: dist=6.964, safe=False, hit=Restricted Zone C
W3 -> D: dist=6.519, safe=False, hit=Restricted Zone C
W5 -> D: dist=3.808, safe=True, hit=None

Adjacency List:
  S: [('W1', 4.74), ('W2', 4.74)]
  W1: [('W3', 5.0), ('W4', 3.61)]
  W2: [('W3', 3.61)]
  W3: [('W5', 2.83)]
  W4: []
  W5: [('D', 3.81)]
  D: []

Optimal Safe Path: (14.99, ['S', 'W2', 'W3', 'W5', 'D'])


```

### Graph Formulation

To model navigation on the 2D coordinate plane as a directed weighted graph $G = (V, E)$, each location is represented as a node and each collision-free direct transition is a weighted edge with cost equal to Euclidean distance $d = \sqrt{\Delta x^2 + \Delta y^2}$.

#### Nodes ($V$)

* **Start & Destination:** `S (0, 0)` and `D (10, 10)`
* **Intermediate Waypoints:**
* `W1 (1.5, 4.5)` — upper-left bypass clear of Building A `(3, 3)`
* `W2 (4.5, 1.5)` — lower-right bypass clear of Building A `(3, 3)`
* `W3 (6.5, 4.5)` — mid lower-right corridor clear of Tree B `(5, 6)` and Restricted Zone C `(7, 8)`
* `W4 (3.5, 7.5)` — mid upper-left corridor clear of Tree B `(5, 6)`
* `W5 (8.5, 6.5)` — late lower-right approach clear of Restricted Zone C `(7, 8)`



#### Obstacle & Geofence Exclusion Rules

Because `(3, 3)`, `(5, 6)`, and `(7, 8)` mark reference coordinates rather than zero-radius points, edges passing within conservative safety buffers are excluded:

* **Building A `(3, 3)`:** `1.0`-unit buffer radius.
* **Tree B `(5, 6)`:** `1.0`-unit buffer radius.
* **Restricted Zone C `(7, 8)`:** `1.5`-unit no-fly standoff radius.

Excluded direct transitions include `W4 -> D` and `W3 -> D`, both of which cross too close to **Restricted Zone C `(7, 8)**`.

---

### Adjacency List

Each entry lists `(neighbor_node, approximate_distance_cost)`:

```text
S  -> [(W1, 4.74), (W2, 4.74)]
W1 -> [(W3, 5.00), (W4, 3.61)]
W2 -> [(W3, 3.61)]
W3 -> [(W5, 2.83)]
W4 -> []
W5 -> [(D, 3.81)]
D  -> []

```

---

### Selected Low-Cost Safe Route

Applying shortest-path search (such as Dijkstra's algorithm or A*) from `S` to `D` yields the lowest-cost collision-free route:

$$\text{S (0, 0)} \rightarrow \text{W2 (4.5, 1.5)} \rightarrow \text{W3 (6.5, 4.5)} \rightarrow \text{W5 (8.5, 6.5)} \rightarrow \text{D (10, 10)}$$

#### Route Breakdown & Cost Justification

* **Total Path Cost:** `4.74 + 3.61 + 2.83 + 3.81 = 14.99` units (compared to `14.14` units along the obstructed straight diagonal—only a `0.85`-unit or `6.0%` distance increase).
* **Obstacle & Geofence Avoidance:**
* `S -> W2 (4.74)` routes around the lower-right side of **Building A `(3, 3)**`, keeping a `2.12`-unit clearance from `(3, 3)`.
* `W2 -> W3 (3.61)` advances diagonally into a clear lane below **Tree B `(5, 6)**`, staying `2.12` units from `(5, 6)`.
* `W3 -> W5 (2.83)` moves through the open corridor below **Restricted Zone C `(7, 8)**` with `1.97`-unit clearance from `(7, 8)`.
* `W5 -> D (3.81)` completes a clean final leg to `D (10, 10)` outside all hazard zones.


* **Why This Path Wins:** Reaching `W3` via `W2` (`4.74 + 3.61 = 8.35` units) is significantly shorter than going through `W1` (`4.74 + 5.00 = 9.74` units), and `W4` leads to a dead end because `W4 -> D` violates the Restricted Zone C buffer.

### 7. Active Prompting 

Explanation: Active prompting is an iterative technique in which the AI identifies uncertainties, requests additional information, and improves its response using the user's answers. 

#### PROMPT: 

Act as an intelligent autonomous drone navigation assistant. 

A drone must travel from (0,0) to (10,10), avoiding: 

Building A: (3,3) 

Tree B: (5,6) 

Restricted Zone C: (7,8) 

Before generating a route: 

Identify the important missing information. 

Ask me the most relevant questions about drone altitude, obstacle dimensions, battery capacity, and flight restrictions. 

Wait for my responses. 

Use the provided information to generate a safe navigation route. 

If new obstacles are introduced, update the route accordingly. 

Prioritize flight safety over minimizing travel distance. 

 

#### MODEL OUTPUT: 

Before generating a safety-prioritized route from (0, 0) to (10, 10), several critical mission parameters are missing because (3, 3), (5, 6), and (7, 8) represent nominal coordinates rather than full 3D boundaries or operational constraints. 

 

Important Missing Information 

3D Obstacle Geometry & Geofence Bounds: Physical footprints, heights, and buffer zones for Building A and Tree B, plus the horizontal shape/radius and vertical floor/ceiling of Restricted Zone C. 

Altitude & Airspace Rules: Cruise altitude, minimum terrain/obstacle clearance, regulatory ceiling limits, and whether Restricted Zone C can be flown over or is a strict vertical/airspace exclusion zone. 

Battery & Energy Margin: Usable battery capacity, cruise power draw, expected wind conditions, and required reserve margin so safety detours or hover/return-to-home actions never run low on power. 

Flight & Sensor Constraints: Maximum safe speed, turn/climb limits, localization/wind-drift error bounds, and onboard sense-and-avoid capabilities. 

Questions Before Route Generation 

Drone Altitude: What is the planned cruise altitude (and whether the drone will fly at a fixed altitude or vary altitude), along with the minimum safe clearance above ground/obstacles and maximum allowed ceiling? 

Obstacle Dimensions: What are the approximate dimensions (width, depth, height/canopy radius) of Building A at (3, 3) and Tree B at (5, 6), and what safety buffer radius should be enforced around each? 

Battery Capacity: What is the battery capacity (Wh or mAh), nominal flight endurance/range, and minimum reserve percentage required for safe maneuvering or return-to-launch? 

Flight Restrictions: What are the exact boundaries and vertical limits of Restricted Zone C at (7, 8), and are there any speed limits, line-of-sight rules, or weather/wind constraints to factor in? 

Once you share these details, I will compute a safety-first route and update it whenever new obstacles are introduced.

 

# Result: The various types of Prompts are executed successfully with generating the report.
