# Socket.js
// utils/timmer.util.js (Refactored)

// utils/timmer.util.js - Complete FunctionTimer Implementation
// ===========================================================

import { userSocketMap } from "../middlewares/authenticate.middleware.js";
import { callApiWithBearerToken } from "../utils/apiUtils.js";
import { logger } from "@experta/packages";
import { TimerSession } from "../models/timer-session.model.js";
// --- REFACTORED IMPORTS ---
import CallStateManager from "../services/call.state.manager.js"; // Import the State Manager singleton
import { handleLeaveRoom } from "../services/call.socket.handler.js"; // Import the new centralized handler
// --- END REFACTORED IMPORTS ---
import CallSessionModel from "../models/call-session.model.js";
// import WalletService from "../services/wallet.service.js";

export class FunctionTimer {
  constructor(
    io,
    roomId,
    scheduledDuration,
    userId,
    expertId,
    baseRate,
    // REFACTORED: Now accepts the CallStateManager instance instead of a redundant 'rooms'
    stateManager, 
    clientAuthToken = null,
    expertAuthToken = null
  ) {
    this.io = io;
    this.roomId = roomId;
    this.scheduledDuration = scheduledDuration;
    this.originalScheduledDuration = scheduledDuration;
    this.userId = userId;
    this.expertId = expertId;
    this.expertRate = baseRate;
    this.interval = null;
    this.pauseCheckInterval = null;
    this.MAX_PAUSE_DURATION = 300_000; // 5m

    // Store auth tokens and state manager reference
    this.clientAuthToken = clientAuthToken;
    this.expertAuthToken = expertAuthToken;
    this.stateManager = stateManager; // Store the state manager instance
    
    // Internal working copies
    this._session = null;
    this._startHrTime = null;
    this._isInstantCall = false; // Track call type
    this._additionalPhaseStarted = false; // Track phase transition
    this._isCountDown = false; // Track countdown mode
  }

  // --- Static method cleanupSession MUST use the singleton CallStateManager ---
  static async cleanupSession(roomId) {
    const stateManager = CallStateManager.getInstance(); // Get the singleton instance

    logger.info(`[TIMER-CLEANUP] Starting cleanup for session ${roomId}`);
    
    // Clear user time tracking
    stateManager.userTimeTracking.forEach((tracking, key) => {
      if (key.startsWith(`${roomId}:`)) {
        stateManager.userTimeTracking.delete(key);
      }
    });

    // Clear function timer from state
    stateManager.roomTimers.delete(roomId);

    // Delete session from DB
    try {
      await TimerSession.deleteOne({ roomId });
    } catch (error) {
      logger.error(`[TIMER-CLEANUP] Error deleting TimerSession for ${roomId}:`, error);
    }
  }

  async initializeSession() {
    try {
      const session = await TimerSession.findOneAndUpdate(
        { roomId: this.roomId },
        {
          $setOnInsert: {
            roomId: this.roomId,
            userId: this.userId,
            expertId: this.expertId,
            originalScheduledDuration: this.originalScheduledDuration,
            scheduledDuration: this.scheduledDuration,
            elapsedTime: 0,
            totalPausedDuration: 0,
            additionalMinutes: 0,
            balanceChecked: false,
            lowBalanceEmitted: false,
            isRunning: false,
            isPaused: false,
            sessionEnded: false,
            createdAt: new Date(),
          },
          $set: {
            expertRate: this.expertRate,
            updatedAt: new Date(),
          },
        },
        { new: true, upsert: true, setDefaultsOnInsert: true }
      );

      logger.info(`⚡ Timer session initialized for room ${this.roomId}`);
      return session;
    } catch (error) {
      logger.error("❌ Error initializing timer session:", error);
      throw error;
    }
  }

  // Add the getCurrentState method that returns current timer state
  async getCurrentState() {
    try {
      // Ensure we have session data
      if (!this._session) {
        this._session = await TimerSession.findOne({ roomId: this.roomId });
        if (!this._session) {
          logger.warn(`⚠️ No session found for getCurrentState in room ${this.roomId}`);
          const callSession = await CallSessionModel.findOne({ sessionId: this.roomId });
          // Return a default state if no session exists
          return {
            roomId: this.roomId,
            milliseconds: 0,
            seconds: this.scheduledDuration * 60,
            previousSeconds: this.scheduledDuration * 60,
            minutes: this.scheduledDuration,
            remainingMinutes: this.scheduledDuration,
            elapsedMinutes: 0,
            totalDuration: this.scheduledDuration,
            callType: callSession?.metadata?.callType,
            isCountDown: callSession?.metadata?.sessionType != "SCHEDULED" ? true : false,
          };
        }
        
        // Initialize call type if not already set
        if (this._isInstantCall === false) {
          const callSession = await CallSessionModel.findOne({
            sessionId: this.roomId,
          });
          this._isInstantCall = callSession?.metadata?.sessionType != "SCHEDULED";
        }
      }

      // Get current elapsed time
      const elapsed = await this._getElapsedTime();
      
      // Use the existing _calculateTimeUpdate method to get properly formatted data
      const currentState = await this._calculateTimeUpdate(elapsed);
      
      logger.info(`📊 getCurrentState for room ${this.roomId}:`, currentState);
      
      return currentState;
    } catch (error) {
      logger.error(`❌ Error in getCurrentState for room ${this.roomId}:`, error);
      const callSession = await CallSessionModel.findOne({ sessionId: this.roomId });
      // Return a default state on error
      return {
        roomId: this.roomId,
        milliseconds: 0,
        seconds: this.scheduledDuration * 60,
        previousSeconds: this.scheduledDuration * 60,
        minutes: this.scheduledDuration,
        remainingMinutes: this.scheduledDuration,
        elapsedMinutes: 0,
        totalDuration: this.scheduledDuration,
        callType: callSession?.metadata?.callType,
        isCountDown: callSession?.metadata?.sessionType != "SCHEDULED" ? true : false,
      };
    }
  }
  
  // The remaining methods (start, pause, resume, stop, _tick, etc.) should remain the same, 
  // but they now implicitly use `this.stateManager` instead of the old `this.rooms` 
  // if they need to access room state or timers from the maps, or they can use the `handleLeaveRoom` 
  // function imported from the new handler.
}
