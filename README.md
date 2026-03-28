# Astar-Maze-Solverimport heapq

# Manhattan Distance
def heuristic(a, b):
    return abs(a[0] - b[0]) + abs(a[1] - b[1])

# A* Algorithm
def astar(grid, start, target):
    R, C = len(grid), len(grid[0])

    pq = []
    heapq.heappush(pq, (0, start))

    came_from = {}
    g_cost = {start: 0}

    while pq:
        _, current = heapq.heappop(pq)

        if current == target:
            path = []
            while current in came_from:
                path.append(current)
                current = came_from[current]
            path.append(start)
            path.reverse()
            return path, len(path) - 1

        for dx, dy in [(-1,0),(1,0),(0,-1),(0,1)]:
            nx, ny = current[0] + dx, current[1] + dy

            if 0 <= nx < R and 0 <= ny < C and grid[nx][ny] == 0:
                new_cost = g_cost[current] + 1

                if (nx, ny) not in g_cost or new_cost < g_cost[(nx, ny)]:
                    g_cost[(nx, ny)] = new_cost
                    f_cost = new_cost + heuristic((nx, ny), target)
                    heapq.heappush(pq, (f_cost, (nx, ny)))
                    came_from[(nx, ny)] = current

    return None, None


# ===== MAIN =====
def main():
    print("Choose case:")
    print("1 = Case 1 (Path found)")
    print("2 = Case 2 (No path)")
    
    choice = input("Enter choice: ")

    if choice == "1":
        grid = [
            [0,0,0,0],
            [1,1,0,1],
            [0,0,0,0],
            [0,1,1,0]
        ]
        start = (0,0)
        target = (3,3)

    elif choice == "2":
        grid = [
            [0,1,0],
            [0,1,0],
            [0,1,0]
        ]
        start = (0,0)
        target = (2,2)

    else:
        print("Invalid choice")
        return

    path, cost = astar(grid, start, target)

    if path:
        print(f"\nPath found with cost {cost} using A*")
        print("Shortest Path:", path)
    else:
        print("\nPath not found using A*")


if __name__ == "__main__":
    main()

