you have a function fn whose calls emits side effects and whose calls needs throttled in terms of avoiding sideeffects for n-1 consecutive calls of n calls within a [treshhold] period of time

```Clojure
(defn throttle [λ treshhold]
  (let [state {:λ λ :last (atom nil) :task (atom nil) :args (atom nil)}
        λ' (fn [state & opts]
             (let [_ (reset! (:args state) opts)
                   now (System/currentTimeMillis)
                   last (-> state :last deref)
                   task (-> state :task deref)]
               (if (and 
                    last
                    (< now (+ last treshhold)))
                 (do
                   (if task (.cancel task))
                   (let [task (proxy [TimerTask] []
                                (run [] (do
                                          (reset! (:last state) now)
                                          (apply (:λ state) (-> state :args deref)))))
                         _ (reset! (:task state) task)]
                     (. (new Timer) (schedule task (long treshhold))))
                   )
                 ;;else
                 (do
                   (reset! (:last state) now)
                   (apply (:λ state) (-> state :args deref))))
               ))]
    (partial λ' state)))
```