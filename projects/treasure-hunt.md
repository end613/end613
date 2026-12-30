[Everett De Bree](https://github.com/end613) / CS 370

# Treasure Hunt

**Python · Keras · NumPy · Deep Q-learning**  
[Project repository](https://github.com/end613/SNHU_CS-370) · [Notebook export](https://github.com/end613/SNHU_CS-370/blob/main/Everett_DeBree_ProjectTwo.html)

The agent starts in a random open cell and tries to reach the treasure. The course supplied the maze, rewards, model setup and replay helpers. I wrote the training loop that chooses moves, records their outcomes and updates the model.

## How the agent chooses

Early in training, trying a random valid move gives the agent more examples to learn from. As exploration decreases, the model’s predictions guide more of its decisions.

```python
# Explore or exploit
valid_actions = qmaze.valid_actions()
if np.random.rand() < epsilon:
    action = random.choice(valid_actions)
else:
    action = np.argmax(experience.predict(previous_envstate))

# Apply action to environment
env_state, reward, game_status = qmaze.act(action)
```

There’s a useful edge case here. The random branch chooses from the valid actions, while the prediction branch takes the highest score across all actions. I would test what happens when that score points into a wall, then compare the result with a version that scores only legal moves.

## How a move becomes a training example

After each move the loop records the previous observation, action, reward, next observation and game status. It samples a batch from memory and updates the model. A separate target network periodically receives a copy of the current weights.

```python
# Store episode in replay memory
episode = [previous_envstate, action, reward, env_state, game_status]
experience.remember(episode)

# Train the model using replay data
inputs, targets = experience.get_data(data_size)
batch_loss = model.train_on_batch(inputs, targets)
```

## What the run shows

I tracked loss, wins and a rolling win rate during training. The saved log ends at epoch 37 because that run was interrupted. To evaluate a finished model, I would run the completion check from every open starting position and record which routes still fail.
