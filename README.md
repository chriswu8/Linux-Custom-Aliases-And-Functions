# Linux-Custom-Aliases-Functions

# Custom Aliases
alias c='clear'
alias e='echo'
alias h='history'
alias ch='history -c'
alias r='rm -rf'
alias u='sudo apt update'
alias i='sudo apt install'
alias downloads='cd /mnt/c/Users/cwu/Downloads'
alias desktop='cd "/mnt/c/Users/cwu/Desktop"'
alias documents='cd /mnt/c/Users/cwu/Documents/Linux'
alias t='touch'
alias md='mkdir'
alias n='nano ~/.bashrc'
alias s='source ~/.bashrc'
alias tt='tar -tvjf' # List contents of a bzip2-compressed tar archive
alias tc='tar -cvjf' # Create a new bzip2-compressed tar archive
alias tx='tar -xvjf' # Extract contents of a bzip2-compressed tar archive
alias tr='tar -rvjf' # Append files to an existing bzip2-compressed tar archive
alias ttg='tar -tvzf' # List contents of a gzip-compressed tar archive
alias tcg='tar -cvzf' # Create a new gzip-compressed tar archive
alias txg='tar -xvzf' # Extract contents of a gzip-compressed tar archive
alias trg='tar -rvzf' # Append files to an existing gzip-compressed tar archive
alias mutable='sudo chattr -R -i'
alias immutable='sudo chattr -R +i'
alias toc='cd "$HOME/.Selenium/TOC_Check/docs-audit"'
alias ..='cd ..'
alias ...='cd ../..'
alias d='TZ="America/Vancouver" date'
alias v='ls -1v | pr -1 -t'   # Lists contents numerically in 1 column.
alias v2='ls -1v | pr -2 -t'   # Lists contents numerically in 2 columns.
alias v3='ls -1v | pr -3 -t'   # Lists contents numerically in 3 columns.
alias v4='ls -1v | pr -4 -t'   # Lists contents numerically in 4 columns.
alias v5='ls -1v | pr -5 -t'   # Lists contents numerically in 5 columns.
alias v6='ls -1v | pr -6 -t'   # Lists contents numerically in 6 columns.
alias v7='ls -1v | pr -7 -t'   # Lists contents numerically in 7 columns.
alias v8='ls -1v | pr -8 -t'   # Lists contents numerically in 8 columns.
alias v9='ls -1v | pr -9 -t'   # Lists contents numerically in 9 columns.
alias v10='ls -1v | pr -10 -t' # Lists contents numerically in 10 columns.
alias cwu='sudo chown -R cwu:cwu' # Recursively sets ownership to user 'cwu'.

# Custom Functions

# Sit–Stand Tracker
sst() {
    local log_file="$HOME/.sitstand.log"
    local state_file="$HOME/.sitstand_state"
    local now=$(date +%s)
    local action="$1"
    local sit_limit=$((25*60))   # 25 minutes sitting limit

    # Helper to print big letters
    bigtext() {
        local word="$1"
        if [[ "$word" == "sit" || "$word" == "SIT" ]]; then
            echo "SITTING" | figlet -c -f big
        elif [[ "$word" == "stand" || "$word" == "STAND" ]]; then
            echo "STANDING" | figlet -c -f big
        else
            echo "$word" | figlet -c -f big
        fi
    }

    # Record elapsed time for previous state
    record_state() {
        if [[ -f "$state_file" ]]; then
            local prev_state prev_time
            read prev_state prev_time < "$state_file"
            local elapsed=$((now - prev_time))
            echo "$prev_state $elapsed $(date '+%Y-%m-%d')" >> "$log_file"
        fi
    }

    # Compute total sitting time for today
    sit_total_today() {
        local today=$(date '+%Y-%m-%d')
        local sit_total=0
        while read state secs day; do
            [[ "$day" == "$today" ]] || continue
            if [[ "$state" == "sit" ]]; then
                sit_total=$((sit_total + secs))
            fi
        done < "$log_file"

        # If still sitting now, add ongoing session
        if [[ -f "$state_file" ]]; then
            read curr_state start_time < "$state_file"
            if [[ "$curr_state" == "sit" && "$today" == "$(date -d @$start_time '+%Y-%m-%d')" ]]; then
                sit_total=$((sit_total + (now - start_time)))
            fi
        fi
        echo $sit_total
    }

    # Reminder logic for sitting
    sit_reminder() {
        local elapsed=$1
        if (( elapsed < sit_limit )); then
            local remaining=$((sit_limit - elapsed))
            printf "   |   Consider standing in %02d:%02d:%02d" \
                $((remaining/3600)) $(((remaining/60)%60)) $((remaining%60))
        else
            printf "   |   Consider standing now. Sitting for %02d:%02d:%02d" \
                $((elapsed/3600)) $(((elapsed/60)%60)) $((elapsed%60))
        fi
    }

    case "$action" in
        sit|stand)
            record_state
            echo "$action $now" > "$state_file"
            clear
            bigtext "${action^^}"
            echo "Started at: $(date -d @$now '+%H:%M:%S (in UTC)')"
            echo "Press Ctrl+C to stop displaying the timer (session still tracked)."
            while true; do
                sleep 1
                local current=$(date +%s)
                local elapsed=$((current - now))
                printf "\rElapsed time: %02d:%02d:%02d" \
                    $((elapsed/3600)) $(((elapsed/60)%60)) $((elapsed%60))
                if [[ "$action" == "sit" ]]; then
                    sit_reminder $elapsed
                else
                    local sit_total=$(sit_total_today)
                    printf "   |   Total Sitting Today: %02d:%02d:%02d" \
                        $((sit_total/3600)) $(((sit_total/60)%60)) $((sit_total%60))
                fi
            done
            ;;
        status)
            if [[ -f "$state_file" ]]; then
                read curr_state start_time < "$state_file"
                clear
                bigtext "${curr_state^^}"
                echo "Current mode: $curr_state"
                echo "Started at: $(date -d @$start_time '+%H:%M:%S (in UTC)')"
                echo "Press Ctrl+C to exit status view."
                while true; do
                    sleep 1
                    local current=$(date +%s)
                    local elapsed=$((current - start_time))
                    printf "\rElapsed time: %02d:%02d:%02d" \
                        $((elapsed/3600)) $(((elapsed/60)%60)) $((elapsed%60))
                    if [[ "$curr_state" == "sit" ]]; then
                        sit_reminder $elapsed
                    else
                        local sit_total=$(sit_total_today)
                        printf "   |   Total Sitting Today: %02d:%02d:%02d" \
                            $((sit_total/3600)) $(((sit_total/60)%60)) $((sit_total%60))
                    fi
                done
            else
                echo "No active sit/stand session found. Use 'sst sit' or 'sst stand' to start."
            fi
            ;;
        eod)
            record_state
            local sit_total=0
            local stand_total=0
            local today=$(date '+%Y-%m-%d')
            while read state secs day; do
                [[ "$day" == "$today" ]] || continue
                if [[ "$state" == "sit" ]]; then
                    sit_total=$((sit_total + secs))
                else
                    stand_total=$((stand_total + secs))
                fi
            done < "$log_file"
            echo "=== End of Day Report ($(date '+%Y-%m-%d')) ==="
            echo "Total Sitting:  $(date -u -d @"$sit_total" +%H:%M:%S)"
            echo "Total Standing: $(date -u -d @"$stand_total" +%H:%M:%S)"
            ;;
        *)
            echo "Usage: sst {sit|stand|status|eod}"
            ;;
    esac
}

cp() {
    local file="$1"
    shift
    # If more than one destination, loop through them
    if [ "$#" -gt 1 ]; then
        for dir in "$@"; do
            command cp "$file" "$dir"/
        done
    else
        # Default to normal cp behavior
        command cp "$file" "$1"
    fi
}
mutability() {
  local target="$1"
  if [[ -z "$target" ]]; then
    echo "Usage: mutability <path>."
    return 2
  fi
  if [[ ! -e "$target" ]]; then
    echo "Not found: $target."
    return 2
  fi
  if ! command -v lsattr >/dev/null 2>&1; then
    echo "lsattr not found. Install package e2fsprogs."
    return 2
  fi

  local abs
  abs="$(readlink -f -- "$target" 2>/dev/null || echo "$target")"
  case "$abs" in
    /mnt/*)
      echo "The path resides on a Windows-mounted filesystem."
      echo "Extended attributes are unsupported here; treat it as mutable."
      return 0
      ;;
  esac

  if [[ -d "$target" ]]; then
    local dattr
    dattr="$(lsattr -d -- "$target" 2>/dev/null | awk '{print $1}')"
    if [[ "$dattr" == *i* ]]; then
      echo "Directory '$target' is IMMUTABLE."
      echo "File creation, deletion, and renaming are blocked inside it."
      return 0
    fi
    local total=0 immut=0
    while read -r flags path; do
      [[ -z "$flags" || -z "$path" ]] && continue
      (( total++ ))
      [[ "$flags" == *i* ]] && (( immut++ ))
    done < <(lsattr -R -- "$target" 2>/dev/null)
    echo "Directory '$target' is MUTABLE."
    echo "$immut of $total entries inside have +i."
  else
    local fattr
    fattr="$(lsattr -- "$target" 2>/dev/null | awk '{print $1}')"
    if [[ "$fattr" == *i* ]]; then
      echo "File '$target' is IMMUTABLE."
    else
      echo "File '$target' is MUTABLE."
    fi
  fi
}
sw() {
    local start now elapsed hours minutes seconds millis key date_cmd

    # Clear any partially typed line left in Readline when invoked via a key binding.
    if [[ -n "${READLINE_LINE-}" ]]; then
        READLINE_LINE=""
        READLINE_POINT=0
    fi

    # Choose GNU date. Prefer 'date' if it supports %3N; fall back to 'gdate'.
    date_cmd=date
    if ! $date_cmd +%s%3N >/dev/null 2>&1; then
        if command -v gdate >/dev/null 2>&1; then
            date_cmd=gdate
        else
            printf 'Error: GNU date required for millisecond precision.\n' >&2
            return 1
        fi
    fi

    tput civis
    trap 'tput cnorm; echo; trap - INT TERM EXIT' INT TERM EXIT

    start=$($date_cmd +%s%3N)
    printf 'Stopwatch started. Press Space to stop.\n'

    while true; do
        # Stop on a single Space press.
        if IFS= read -rsn1 -t 0.05 key && [[ $key == " " ]]; then
            now=$($date_cmd +%s%3N)
            elapsed=$((now - start))
            hours=$((elapsed / 3600000))
            minutes=$(((elapsed % 3600000) / 60000))
            seconds=$(((elapsed % 60000) / 1000))
            millis=$((elapsed % 1000))
            printf '\rElapsed time: %02d:%02d:%02d.%03d\n' \
                   "$hours" "$minutes" "$seconds" "$millis"
            break
        fi

        now=$($date_cmd +%s%3N)
        elapsed=$((now - start))
        hours=$((elapsed / 3600000))
        minutes=$(((elapsed % 3600000) / 60000))
        seconds=$(((elapsed % 60000) / 1000))
        millis=$((elapsed % 1000))
        printf '\rElapsed time: %02d:%02d:%02d.%03d' \
               "$hours" "$minutes" "$seconds" "$millis"
    done

    tput cnorm
    trap - INT TERM EXIT
}
