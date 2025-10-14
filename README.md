export GREP_COLORS='mt=7'

# Custom Aliases
alias c='clear'
alias h='history'
alias ch='history -c'
alias e='echo'
alias r='rm -rf'
alias u='sudo apt full-upgrade'
alias i='sudo apt install'
alias downloads='cd /mnt/c/Users/chris/Downloads'
alias desktop='cd /mnt/c/Users/chris/OneDrive/Desktop'
alias documents='cd /mnt/c/Users/chris/Documents/Linux\ Practice'
alias t='touch'
alias md='mkdir'
alias n='nano ~/.bashrc'
alias s='source ~/.bashrc'
alias ttb='tar -tvjf' # List contents of a bzip2-compressed tar archive
alias tcb='tar -cvjf' # Create a new bzip2-compressed tar archive
alias txb='tar -xvjf' # Extract contents of a bzip2-compressed tar archive
alias trb='tar -rvjf' # Append files to an existing bzip2-compressed tar archive
alias ttg='tar -tvzf' # List contents of a gzip-compressed tar archive
alias tcg='tar -cvzf' # Create a new gzip-compressed tar archive
alias txg='tar -xvzf' # Extract contents of a gzip-compressed tar archive
alias trg='tar -rvzf' # Append files to an existing gzip-compressed tar archive
alias path='echo $PATH | tr ":" "\n"'
alias f="grep -rinHE"
alias nu='sudo useradd -m'
alias du='sudo userdel -r'
alias cpw='sudo passwd'
alias ..='cd ..'
alias ...='cd ../..'
alias ....='cd ../../..'
alias gs='git status'
alias gc='git commit -m'
alias ga='git add .'
alias gp='git push'
alias gcb='git checkout -b'
alias gco='git checkout'
alias d='TZ="America/Vancouver" date'
alias mutable='sudo chattr -R +i'
alias immutable='sudo chattr -R -i'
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
alias cwu='sudo chown -R cwu:cwu'


# ASCII text banners and images
alias artA1='figlet "Linux Rocks"'
alias artA2='toilet "Hello WSL"'
alias artA3='cbonsai'
# ASCII cow and fortune
alias artB1='fortune | cowsay'
# Fun animations
alias artC1='sl'
alias artC2='cmatrix'
alias artC3='asciiquarium'
alias artC4='cacafire'
# ASCII boxes
alias artD1='fortune | boxes -d cat'

########################################################
# # # # # # # # # # Custom Functions # # # # # # # # # #
########################################################

# For bashrc backup
function bashrc {
  # Detect Desktop path (OneDrive or local)
  if [ -d "/mnt/c/Users/chris/OneDrive/Desktop" ]; then
    local dest="/mnt/c/Users/chris/OneDrive/Desktop/bashrc.txt"
  else
    local dest="/mnt/c/Users/chris/Desktop/bashrc.txt"
  fi

  # Print and save simultaneously
  cat ~/.bashrc | tee >(cat > "$dest") >/dev/tty

  echo ""
  echo "✅ Saved copy to: $dest"
}

# Useful for piping cat/etc/... content
table() {
  if [ -t 0 ] && [ $# -eq 0 ]; then
    echo "Usage: table [FILE]"
    echo "  or: <command> | table"
    echo ""
    echo "Examples:"
    echo "  table /etc/passwd"
    echo "  cut -d: -f1,2 /etc/passwd | table"
    echo "  cut -d: -f1,2,6 /etc/passwd | table"
    echo "  cut -d: -f1,3,4 /etc/passwd | table"
    return
  fi

  local file="${1:-/dev/stdin}"

  # Use process substitution to read the same data twice, even from stdin
  if [ "$file" = "/dev/stdin" ]; then
    local tmp=$(mktemp)
    cat > "$tmp"
    if [ ! -s "$tmp" ]; then
      echo "Error: No input provided via stdin. Use 'table <file>' or pipe data, e.g., 'cat file | table'."
      rm "$tmp"
      return 1
    fi
    awk -F: '
    function rep(ch, n, s, i) { s=""; for (i=0; i<n; i++) s=s ch; return s }
    NR==FNR {
      for (i=1; i<=NF; i++) w[i] = (length($i) > w[i]) ? length($i) : w[i]
      nf = NF
      if (NR==1) {
        split($0, fl, ":")
        num2 = (fl[2] ~ /^[0-9]+$/) ? 1 : 0
        num3 = (fl[3] ~ /^[0-9]+$/) ? 1 : 0
        num4 = (fl[4] ~ /^[0-9]+$/) ? 1 : 0
      }
      next
    }
    FNR==1 {
      if (nf == 7) {
        header[1] = "Username"
        header[2] = "Password"
        header[3] = "UID"
        header[4] = "GID"
        header[5] = "GECOS (Description)"
        header[6] = "Home Directory"
        header[7] = "Shell"
      } else if (nf == 2) {
        if (num2) {
          header[1] = "Username"
          header[2] = "UID"
        } else {
          header[1] = "Username"
          header[2] = "Password"
        }
      } else if (nf == 3) {
        if (num2) {
          header[1] = "Username"
          header[2] = "UID"
          if (num3) {
            header[3] = "GID"
          } else {
            header[3] = "Home Directory"
          }
        } else {
          header[1] = "Username"
          header[2] = "Password"
          if (num3) {
            header[3] = "UID"
          } else {
            header[3] = "Home Directory"
          }
        }
      } else {
        for (i=1; i<=nf; i++) header[i] = "Field_" i
      }
      for (i=1; i<=nf; i++) {
        h[i] = (i in header) ? header[i] : "Field_" i
        w[i] = (length(h[i]) > w[i]) ? length(h[i]) : w[i]
      }
      printf("|"); for (i=1; i<=nf; i++) printf(" %-*s |", w[i], h[i]); printf("\n")
      printf("|"); for (i=1; i<=nf; i++) printf(" %s |", rep("-", w[i])); printf("\n")
    }
    { printf("|"); for (i=1; i<=NF; i++) printf(" %-*s |", w[i], $i); printf("\n") }
    ' "$tmp" "$tmp"
    rm "$tmp"
  else
    awk -F: '
    function rep(ch, n, s, i) { s=""; for (i=0; i<n; i++) s=s ch; return s }
    NR==FNR {
      for (i=1; i<=NF; i++) w[i] = (length($i) > w[i]) ? length($i) : w[i]
      nf = NF
      next
    }
    FNR==1 {
      if (nf == 7) {
        header[1] = "Username"
        header[2] = "Password"
        header[3] = "UID"
        header[4] = "GID"
        header[5] = "GECOS (Description)"
        header[6] = "Home Directory"
        header[7] = "Shell"
      } else if (nf == 3) {
        header[1] = "Username"
        header[2] = "Password"
        header[3] = "Home Directory"
      } else if (nf == 2) {
        header[1] = "Username"
        header[2] = "Password"
      } else {
        for (i=1; i<=nf; i++) header[i] = "Field_" i
      }
      for (i=1; i<=nf; i++) {
        h[i] = (i in header) ? header[i] : "Field_" i
        w[i] = (length(h[i]) > w[i]) ? length(h[i]) : w[i]
      }
      printf("|"); for (i=1; i<=nf; i++) printf(" %-*s |", w[i], h[i]); printf("\n")
      printf("|"); for (i=1; i<=nf; i++) printf(" %s |", rep("-", w[i])); printf("\n")
    }
    { printf("|"); for (i=1; i<=NF; i++) printf(" %-*s |", w[i], $i); printf("\n") }
    ' "$file" "$file"
  fi
}


#vvv############################################################vvv#

# Sit–Stand Tracker
#!/usr/bin/env bash

# Sit–Stand Tracker Script
# Tracks sitting and standing durations, provides reminders, and resets daily totals.

sst() {
    local log_file="$HOME/.sitstand.log"
    local state_file="$HOME/.sitstand_state"
    local last_reset_file="$HOME/.sitstand_last_reset"
    local now=$(date +%s)
    local today=$(date '+%Y-%m-%d')
    local action="$1"
    local sit_limit=$((25*60))   # 25-minute sitting limit

    # Print big letters (SITTING/STANDING)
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
            if [[ -n "$prev_state" && -n "$prev_time" ]]; then
                local elapsed=$((now - prev_time))
                echo "$prev_state $elapsed $(date -d @$prev_time '+%Y-%m-%d')" >> "$log_file"
            fi
        fi
    }

    # Reset totals if a new day has started
    reset_if_new_day() {
        if [[ -f "$last_reset_file" ]]; then
            local last_reset
            read last_reset < "$last_reset_file"
            if [[ "$last_reset" != "$today" ]]; then
                echo "$today" > "$last_reset_file"
                > "$log_file"
                echo "stand $now" > "$state_file"  # Default reset to standing
                echo "Daily totals reset for new day ($today)." >&2
            fi
        else
            echo "$today" > "$last_reset_file"
            echo "stand $now" > "$state_file"
        fi
    }

    # Compute total sitting time for today
    sit_total_today() {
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

    # Sitting reminder logic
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

    # Ensure date rollover check before action
    reset_if_new_day

    case "$action" in
        sit|stand)
            record_state
            echo "$action $now" > "$state_file"
            clear
            bigtext "$action"
            echo "Started at: $(TZ='America/Vancouver' date -d @$now '+%H:%M:%S (%Z)')"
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
                if [[ -z "$start_time" ]]; then
                    echo "State file corrupted or empty. Resetting."
                    echo "stand $now" > "$state_file"
                    start_time=$now
                fi
                clear
                bigtext "$curr_state"
                echo "Current mode: $curr_state"
                echo "Started at: $(TZ='America/Vancouver' date -d @$start_time '+%H:%M:%S (%Z)')"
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
            while read state secs day; do
                [[ "$day" == "$today" ]] || continue
                if [[ "$state" == "sit" ]]; then
                    sit_total=$((sit_total + secs))
                else
                    stand_total=$((stand_total + secs))
                fi
            done < "$log_file"

            echo "=== End of Day Report ($today) ==="
            echo "Total Sitting:  $(date -u -d @"$sit_total" +%H:%M:%S)"
            echo "Total Standing: $(date -u -d @"$stand_total" +%H:%M:%S)"

            # Reset everything for new day
            echo "$today" > "$last_reset_file"
            > "$log_file"
            echo "stand $now" > "$state_file"
            echo "Daily totals and timers reset to 0."
            ;;
        *)
            echo "Usage: sst {sit|stand|status|eod}"
            ;;
    esac
}

sst "$@"
#^^^############################################################^^^#

ascii() {
  local start=32
  local end=${1:-126} 
  local cols=7

  local total=$((end - start + 1))
  local rows=$(( (total + cols - 1) / cols ))

  for ((r=0; r<rows; r++)); do
    for ((c=0; c<cols; c++)); do
      idx=$((start + r + c*rows))
      if (( idx <= end )); then
        char=$(printf "\\$(printf '%03o' "$idx")")
        printf "%3d: %-3s  " "$idx" "$char"
      fi
    done
    echo
  done
}

zscore() {
  local x="$1"; shift
  local m=$(mean "$@")
  local sd=$(stdev "$@")
  echo "scale=10; ($x - $m)/$sd" | bc -l
}

mean() {
  if [[ $# -eq 0 ]]; then echo "Usage: mean <numbers...>"; return 2; fi
  local sum=0 count=0
  for n in "$@"; do
    sum=$(echo "$sum + $n" | bc -l)
    ((count++))
  done
  echo "scale=10; $sum/$count" | bc -l
}

# Variance: measure of how spread out numbers are
variance() {
  if [[ $# -eq 0 ]]; then echo "Usage: variance <numbers...>"; return 2; fi
  local m=$(mean "$@")
  local sum=0 count=0
  for n in "$@"; do
    sum=$(echo "$sum + ($n - $m)^2" | bc -l)
    ((count++))
  done
  echo "scale=10; $sum/$count" | bc -l
}

# Standard deviation: the average distance (spread) of data points from the mean
sd() {
  if [[ $# -eq 0 ]]; then echo "Usage: stdev <numbers...>"; return 2; fi
  echo "scale=10; sqrt($(variance "$@"))" | bc -l
}

# Median
median() {
  if [[ $# -eq 0 ]]; then echo "Usage: median <numbers...>"; return 2; fi
  local arr=($(printf "%s\n" "$@" | sort -n))
  local len=${#arr[@]}
  local mid=$((len/2))
  if (( len % 2 == 0 )); then
    echo "scale=10; (${arr[mid-1]} + ${arr[mid]})/2" | bc -l
  else
    echo "${arr[mid]}"
  fi
}

# Mode (most frequent)
mode() {
  if [[ $# -eq 0 ]]; then echo "Usage: mode <numbers...>"; return 2; fi
  printf "%s\n" "$@" | sort -n | uniq -c | sort -nr | awk 'NR==1{print $2}'
}

# Permutations: nPr
perm() {
  if [[ $# -ne 2 ]]; then echo "Usage: perm <n> <r>"; return 2; fi
  echo "define f(x){ if(x<=1) return 1; return x*f(x-1)} f($1)/f($1-$2)" | bc
}

# Combinations: nCr
comb() {
  if [[ $# -ne 2 ]]; then echo "Usage: comb <n> <r>"; return 2; fi
  echo "define f(x){ if(x<=1) return 1; return x*f(x-1)} f($1)/(f($2)*f($1-$2))" | bc
}

ln() {
  if [[ -z "$1" ]]; then
    echo "Usage: ln <number>"
    return 2
  fi
  echo "scale=20; l($1)" | bc -l
}

log() {
  if [[ -z "$1" || -z "$2" ]]; then
    echo "Usage: log <number> <base>"
    return 2
  fi
  echo "scale=20; l($1)/l($2)" | bc -l
}

pi() {
  echo "scale=20; 4*a(1)" | bc -l
}

multiply() {
  if [[ $# -lt 2 ]]; then
    echo "Usage: multiply <num1> <num2> [num3 ...]"
    return 2
  fi
  local expr
  expr=$(IFS="*"; echo "$*")
  echo "$expr" | bc
}

divide() {
  if [[ $# -ne 2 ]]; then
    echo "Usage: divide <num1> <num2>"
    return 2
  fi
  echo "scale=10; $1 / $2" | bc
}

add() {
  if [[ $# -lt 2 ]]; then
    echo "Usage: add <num1> <num2> [num3 ...]"
    return 2
  fi
  local expr
  expr=$(IFS=+; echo "$*")
  echo "$expr" | bc
}

subtract() {
  if [[ $# -lt 2 ]]; then
    echo "Usage: subtract <num1> <num2> [num3 ...]"
    return 2
  fi
  local expr="$1"
  shift
  for n in "$@"; do
    expr="$expr - $n"
  done
  echo "$expr" | bc
}

# Greatest common divisor (Euclidean algorithm)
gcd() {
  local a="$1" b="$2"
  if [[ -z "$a" || -z "$b" ]]; then
    echo "Usage: gcd <a> <b>"
    return 2
  fi
  while (( b != 0 )); do
    local t=$b
    b=$((a % b))
    a=$t
  done
  echo "$a"
}

# Least common multiple
lcm() {
  local a="$1" b="$2"
  if [[ -z "$a" || -z "$b" ]]; then
    echo "Usage: lcm <a> <b>"
    return 2
  fi
  echo $((a * b / $(gcd "$a" "$b")))
}

isprime() {
  local n="$1"
  if [[ -z "$n" ]]; then
    echo "Usage: isprime <n>"
    return 2
  fi
  if (( n < 2 )); then
    echo "Not prime"
    return
  fi
  for ((i=2; i*i<=n; i++)); do
    if (( n % i == 0 )); then
      echo "Not prime"
      return
    fi
  done
  echo "Prime"
}

sqrt() {
  local n="$1"
  if [[ -z "$n" ]]; then
    echo "Usage: sqrt <n>"
    return 2
  fi
  echo "scale=10; sqrt($n)" | bc -l
}

fibonacci() {
  local n="$1"
  if [[ -z "$n" ]]; then
    echo "Usage: fibonacci <terms>"
    return 2
  fi
  local a=0 b=1
  for ((i=0; i<n; i++)); do
    echo -n "$a "
    local next=$((a+b))
    a=$b
    b=$next
  done
  echo
}

factorial() {
  local n="$1"
  if [[ -z "$n" ]]; then
    echo "Usage: factorial <n>"
    return 2
  fi
  echo "define f(x) { if (x<=1) return (1); return (x*f(x-1)); } f($n)" | bc
}

vocab() {
  local list="$HOME/.config/gre_vocab/words.txt"
  local word resp def examples

  # Pick a random word (lowercase) and show it in ASCII.
  word=$(shuf -n1 "$list" | tr '[:upper:]' '[:lower:]')
  printf "%s\n" "$word" | figlet

  # Fetch data from the free dictionary API.
  resp=$(curl -s --fail "https://api.dictionaryapi.dev/api/v2/entries/en/${word}") || {
    echo "Definition: Not available."
    echo "Sample Sentences: None available."
    return
  }

  # Get the first definition.
  def=$(printf "%s" "$resp" | jq -r '
    (.[0].meanings // [])
    | map(.definitions[]?.definition)
    | map(select(. != null))
    | .[0] // empty
  ')
  def=$(echo "$def" | sed -E "s/^[[:space:]]*${word}[[:space:]]*//I")

  # Collect up to 5 unique example sentences.
  examples=$(printf "%s" "$resp" | jq -r '
    (.[0].meanings // [])
    | map(.definitions[]?.example)
    | map(select(. != null))
    | unique
    | .[0:5][]
  ')

  # Print definition.
  if [ -n "$def" ]; then
    echo
    echo "Definition: $def" | fold -s -w 90
  else
    echo
    echo "Definition: Not found."
  fi

  # Print examples.
  echo
  echo "Sample Sentences:"
  if [ -n "$examples" ]; then
    nl -w1 -s") " <(printf "%s\n" "$examples")
  else
    echo "None found."
  fi
}

pow() {
  local base="$1"
  local max_exp="$2"

  if [[ -z "$base" || -z "$max_exp" ]]; then
    echo "Usage: power <base> <max_exponent>"
    return 2
  fi

  for ((i=0; i<=max_exp; i++)); do
    result=$(echo "$base^$i" | bc)
    echo "$base^$i = $result"
  done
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




# ===================================================

# ~/.bashrc: executed by bash(1) for non-login shells.
# see /usr/share/doc/bash/examples/startup-files (in the package bash-doc)
# for examples

# If not running interactively, don't do anything
case $- in
    *i*) ;;
      *) return;;
esac

# don't put duplicate lines or lines starting with space in the history.
# See bash(1) for more options
HISTCONTROL=ignoreboth

# append to the history file, don't overwrite it
shopt -s histappend

# for setting history length see HISTSIZE and HISTFILESIZE in bash(1)
HISTSIZE=1000
HISTFILESIZE=2000

# check the window size after each command and, if necessary,
# update the values of LINES and COLUMNS.
shopt -s checkwinsize

# If set, the pattern "**" used in a pathname expansion context will
# match all files and zero or more directories and subdirectories.
#shopt -s globstar

# make less more friendly for non-text input files, see lesspipe(1)
[ -x /usr/bin/lesspipe ] && eval "$(SHELL=/bin/sh lesspipe)"

# set variable identifying the chroot you work in (used in the prompt below)
if [ -z "${debian_chroot:-}" ] && [ -r /etc/debian_chroot ]; then
    debian_chroot=$(cat /etc/debian_chroot)
fi

# set a fancy prompt (non-color, unless we know we "want" color)
case "$TERM" in
    xterm-color|*-256color) color_prompt=yes;;
esac

# uncomment for a colored prompt, if the terminal has the capability; turned
# off by default to not distract the user: the focus in a terminal window
# should be on the output of commands, not on the prompt
#force_color_prompt=yes

if [ -n "$force_color_prompt" ]; then
    if [ -x /usr/bin/tput ] && tput setaf 1 >&/dev/null; then
	# We have color support; assume it's compliant with Ecma-48
	# (ISO/IEC-6429). (Lack of such support is extremely rare, and such
	# a case would tend to support setf rather than setaf.)
	color_prompt=yes
    else
	color_prompt=
    fi
fi

if [ "$color_prompt" = yes ]; then
    PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
else
    PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w\$ '
fi
unset color_prompt force_color_prompt

# If this is an xterm set the title to user@host:dir
case "$TERM" in
xterm*|rxvt*)
    PS1="\[\e]0;${debian_chroot:+($debian_chroot)}\u@\h: \w\a\]$PS1"
    ;;
*)
    ;;
esac

# enable color support of ls and also add handy aliases
if [ -x /usr/bin/dircolors ]; then
    test -r ~/.dircolors && eval "$(dircolors -b ~/.dircolors)" || eval "$(dircolors -b)"
    alias ls='ls --color=auto'
    #alias dir='dir --color=auto'
    #alias vdir='vdir --color=auto'

    alias grep='grep --color=auto'
    alias fgrep='fgrep --color=auto'
    alias egrep='egrep --color=auto'
fi

# colored GCC warnings and errors
#export GCC_COLORS='error=01;31:warning=01;35:note=01;36:caret=01;32:locus=01:quote=01'

# some more ls aliases
alias ll='ls -alF'
alias la='ls -A'
alias l='ls -CF'

# Add an "alert" alias for long running commands.  Use like so:
#   sleep 10; alert
alias alert='notify-send --urgency=low -i "$([ $? = 0 ] && echo terminal || echo error)" "$(history|tail -n1|sed -e '\''s/^\s*[0-9]\+\s*//;s/[;&|]\s*alert$//'\'')"'

# Alias definitions.
# You may want to put all your additions into a separate file like
# ~/.bash_aliases, instead of adding them here directly.
# See /usr/share/doc/bash-doc/examples in the bash-doc package.

if [ -f ~/.bash_aliases ]; then
    . ~/.bash_aliases
fi

# enable programmable completion features (you don't need to enable
# this, if it's already enabled in /etc/bash.bashrc and /etc/profile
# sources /etc/bash.bashrc).
if ! shopt -oq posix; then
  if [ -f /usr/share/bash-completion/bash_completion ]; then
    . /usr/share/bash-completion/bash_completion
  elif [ -f /etc/bash_completion ]; then
    . /etc/bash_completion
  fi
fi


# Show deterministic Linux learner quote of the day
daily_quote() {
    quotes_file="/usr/share/games/fortunes/linux-quotes"

    # Get day number since epoch (ensures no repeats, keeps rolling past 365)
    day_number=$(date +%j)   # 001–365
    year_number=$(date +%Y)  # current year
    index=$(( ( (year_number - 2025) * 365 + day_number ) % 1000 + 1 ))

    # Extract the quote at this index
    awk -v RS="%" -v idx="$index" 'NR==idx {print}' "$quotes_file"
}

quotes() {
    (cd /usr/share/games/fortunes && nano linux-quotes)
}
command_not_found_handle() {
    # If the command looks like nl + number (e.g., nl5, nl25, nl100)
    if [[ $1 =~ ^nl([0-9]+)$ ]]; then
        width="${BASH_REMATCH[1]}"
        shift
        command nl -w"$width" -s") " "$@"
        return
    fi

    # Otherwise, fall back to the normal error
    echo "bash: $1: command not found"
    return 127
}
