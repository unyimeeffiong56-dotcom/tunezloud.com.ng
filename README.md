<?php
/*
Plugin Name: IndexPilot Enterprise - Google Console Direct Connect
Description: Advanced automated indexing engine connecting straight to the Google Indexing API. Features service account JSON upload processing, real-time balance tracking, and decentralized cryptographic single-use cross-site activation vouchers.
Version: 21.0.1
Author: Bobiski Lay
Text Domain: indexpilot-enterprise
*/

if ( ! defined( 'ABSPATH' ) ) exit;

// ==========================================
// 🎛️ CORE DEPLOYMENT TARGET INTERFACE PROFILE
// ==========================================
define( 'IPG_PLATFORM_MODE', 'personal' ); 

// 🔑 GLOBAL CRYPTOGRAPHIC SECRET SIGNING KEY
define( 'IPG_SIGNING_SALT', 'BobiskiLay_Secure_Matrix_Salt_9981245#@!' );

// 🪙 INITIALIZE SYSTEM OPTION ALLOCATIONS ON ACTIVATION
register_activation_hook( __FILE__, 'ipg_ent_initialize_system' );
function ipg_ent_initialize_system() {
    if ( false === get_option( 'ipg_ent_balance' ) ) {
        update_option( 'ipg_ent_balance', 0 ); 
    }
    if ( false === get_option( 'ipg_burned_vouchers' ) ) {
        update_option( 'ipg_burned_vouchers', array() ); 
    }
    // Assign the updated secure target credential key profile mapping
    update_option( 'ipg_terminal_password_hash', wp_hash_password( 'Godstime@09039518190' ) );
}

// FORCE SYSTEM OVERRIDE CLEARANCE FOR CURRENT INSTALLATIONS
add_action( 'admin_init', function() {
    // If an older hash is lingering, forcefully migrate to your new default profile
    if ( get_option( 'ipg_terminal_password_hash' ) && wp_check_password( 'Godstime@111', get_option( 'ipg_terminal_password_hash' ) ) ) {
        update_option( 'ipg_terminal_password_hash', wp_hash_password( 'Godstime@09039518190' ) );
    }
});

// ==========================================
// ⚙️ SYSTEM SETTINGS SUBMENU ROUTING SUBSYSTEM
// ==========================================
add_action('admin_menu', function () {
    add_options_page(
        'IndexPilot Configuration',
        'IndexPilot', 
        'manage_options',
        'indexpilot-settings-panel',
        'ipg_ent_render_dashboard'
    );
});

// High-Priority Data Action Handlers Running Before Admin Headers Render
add_action('admin_init', function () {
    if ( ! session_id() && ! headers_sent() ) {
        session_start();
    }

    // 🔐 TERMINAL ACCESS CONTROLLER (AUTHENTICATION GATE)
    if ( isset($_POST['ipg_action_terminal_login']) && current_user_can('manage_options') ) {
        check_admin_referer('ipg_ent_terminal_auth_nonce', 'ipg_terminal_nonce_field');
        
        $input_user = isset($_POST['ipg_term_username']) ? trim($_POST['ipg_term_username']) : '';
        $input_pass = isset($_POST['ipg_term_password']) ? trim($_POST['ipg_term_password']) : '';
        
        $stored_hash = get_option( 'ipg_terminal_password_hash' );
        if ( false === $stored_hash ) {
            $stored_hash = wp_hash_password( 'Godstime@09039518190' );
            update_option( 'ipg_terminal_password_hash', $stored_hash );
        }
        
        if ( $input_user === 'Bobiski Lay' && wp_check_password( $input_pass, $stored_hash ) ) {
            $_SESSION['ipg_terminal_authorized'] = true;
            $_SESSION['ipg_terminal_expires'] = time() + 3600; 
            add_settings_error('ipg_ent_messages', 'ipg_success', '🔓 Master Studio Authenticated: Access granted to internal voucher generation matrices.', 'updated');
        } else {
            add_settings_error('ipg_ent_messages', 'ipg_error', '❌ Security Exception: Invalid Administrative Credentials.', 'error');
        }
    }

    // 🔒 TERMINAL DISCONNECT LOGOUT EXIT
    if ( isset($_POST['ipg_action_terminal_logout']) && current_user_can('manage_options') ) {
        unset($_SESSION['ipg_terminal_authorized']);
        unset($_SESSION['ipg_terminal_expires']);
        add_settings_error('ipg_ent_messages', 'ipg_success', '🔒 Master Studio Terminated: Administrative interface locked successfully.', 'updated');
    }

    // 📝 UPDATE MASTER STUDIO PASSWORD ACTION
    if ( isset($_POST['ipg_action_change_password']) && current_user_can('manage_options') ) {
        check_admin_referer('ipg_ent_change_pass_nonce', 'ipg_change_pass_nonce_field');
        
        $has_access = ( defined('IPG_PLATFORM_MODE') && IPG_PLATFORM_MODE === 'admin' ) || ( isset($_SESSION['ipg_terminal_authorized']) && $_SESSION['ipg_terminal_authorized'] === true && time() < $_SESSION['ipg_terminal_expires'] );
        if ( ! $has_access ) return;

        $new_pass = isset($_POST['ipg_new_password']) ? trim($_POST['ipg_new_password']) : '';
        $confirm_pass = isset($_POST['ipg_confirm_password']) ? trim($_POST['ipg_confirm_password']) : '';

        if ( empty($new_pass) || strlen($new_pass) < 6 ) {
            add_settings_error('ipg_ent_messages', 'ipg_error', '❌ Password Change Failed: Password must be at least 6 characters long.', 'error');
        } elseif ( $new_pass !== $confirm_pass ) {
            add_settings_error('ipg_ent_messages', 'ipg_error', '❌ Password Change Failed: New password and confirmation password do not match.', 'error');
        } else {
            update_option( 'ipg_terminal_password_hash', wp_hash_password( $new_pass ) );
            add_settings_error('ipg_ent_messages', 'ipg_success', '🔑 Success: Master Studio password has been successfully changed.', 'updated');
        }
    }

    // 🎫 CROSS-SITE CRYPTOGRAPHIC DECENTRALIZED VOUCHER GENERATOR
    if ( isset($_POST['ipg_action_create_coupon']) && current_user_can('manage_options') ) {
        check_admin_referer('ipg_ent_create_coupon_nonce', 'ipg_create_nonce_field');
        
        $has_access = ( defined('IPG_PLATFORM_MODE') && IPG_PLATFORM_MODE === 'admin' ) || ( isset($_SESSION['ipg_terminal_authorized']) && $_SESSION['ipg_terminal_authorized'] === true && time() < $_SESSION['ipg_terminal_expires'] );
        if ( ! $has_access ) return;

        $raw_seed   = sanitize_text_field(trim($_POST['ipg_coupon_seed']));
        $value_pack = max(100, (int)$_POST['ipg_coupon_value']); 
        
        if ( ! empty($raw_seed) ) {
            $clean_seed = preg_replace('/[^A-Za-z0-9]/', '', strtoupper($raw_seed));
            $unique_id  = wp_generate_password(6, false, false); 
            
            $payload = $value_pack . '-' . $clean_seed . '-' . $unique_id;
            $signature = hash_hmac('sha256', $payload, IPG_SIGNING_SALT);
            $short_sig = substr($signature, 0, 10);
            $generated_code = '205bblyass_' . $payload . '_' . $short_sig . '_#@441£¢';
            
            $local_history = get_option('ipg_generated_local_history', array());
            $local_history[$generated_code] = array(
                'credits' => $value_pack,
                'created' => current_time('mysql')
            );
            update_option('ipg_generated_local_history', $local_history);
            
            add_settings_error('ipg_ent_messages', 'ipg_success', '🎫 New Active Portable Voucher Generated: <code style="user-select:all; font-weight:700; display:block; margin-top:8px; background:#f0f7ff; padding:8px; border:1px solid #b3d7ff; border-radius:4px;">' . esc_html($generated_code) . '</code> containing <strong>' . number_format($value_pack) . '</strong> system processing units. Copy and send this entire string to anyone using this plugin.', 'updated');
        }
    }

    // 🪙 CROSS-SITE TOKEN SECURITY DECODER AND ACTIVATION ENGINE
    if ( isset($_POST['ipg_action_claim_coupon']) && current_user_can('manage_options') ) {
        check_admin_referer('ipg_ent_coupon_nonce_action', 'ipg_ent_coupon_nonce_field');
        
        $submitted_coupon = isset($_POST['ipg_coupon_code']) ? sanitize_text_field(trim($_POST['ipg_coupon_code'])) : '';
        $burned_vouchers   = get_option('ipg_burned_vouchers', array());
        
        if ( empty($submitted_coupon) ) {
            add_settings_error('ipg_ent_messages', 'ipg_error', 'Verification Refusal: Voucher activation fields require string values.', 'error');
            return;
        }

        if ( in_array($submitted_coupon, $burned_vouchers) ) {
            add_settings_error('ipg_ent_messages', 'ipg_error', '❌ Security Exception: This activation voucher has already been claimed and burned on this network site.', 'error');
            return;
        }

        preg_match('/^205bblyass_([0-9]+)-([A-Z0-9]+)-([A-Za-z0-9]+)_([a-f0-9]{10})_#@441£¢$/', $submitted_coupon, $matches);

        if ( $matches ) {
            $allocated_payout = (int) $matches[1];
            $clean_seed       = $matches[2];
            $unique_id        = $matches[3];
            $provided_sig     = $matches[4];

            $rebuild_payload = $allocated_payout . '-' . $clean_seed . '-' . $unique_id;
            $calculated_sig  = substr(hash_hmac('sha256', $rebuild_payload, IPG_SIGNING_SALT), 0, 10);

            if ( hash_equals($calculated_sig, $provided_sig) ) {
                $current_balance = (int) get_option('ipg_ent_balance', 0);
                update_option('ipg_ent_balance', $current_balance + $allocated_payout);
                
                $burned_vouchers[] = $submitted_coupon;
                update_option('ipg_burned_vouchers', $burned_vouchers);
                
                add_settings_error('ipg_ent_messages', 'ipg_success', '🪙 Verification Validated: Allocated processing units (+ ' . number_format($allocated_payout) . ') successfully claimed via cross-site token authorization proof mapping.', 'updated');
            } else {
                add_settings_error('ipg_ent_messages', 'ipg_error', 'Security Exception: Cryptographic voucher target signature corruption detected.', 'error');
            }
        } else {
            add_settings_error('ipg_ent_messages', 'ipg_error', 'Security Exception: Invalid voucher code composition framework configuration.', 'error');
        }
    }

    // 🔑 GOOGLE INTERACTION DECODE PIPELINE IDENTITY FILE ACQUISITION
    if ( isset($_POST['ipg_action_upload_json']) && current_user_can('manage_options') ) {
        check_admin_referer('ipg_ent_upload_nonce_action', 'ipg_ent_nonce_field');
        
        if ( ! empty($_FILES['ipg_ent_json_file']['tmp_name']) ) {
            $file_contents = file_get_contents($_FILES['ipg_ent_json_file']['tmp_name']);
            $decoded_test  = json_decode($file_contents, true);
            
            if ( json_last_error() === JSON_ERROR_NONE && is_array($decoded_test) ) {
                update_option('ipg_ent_google_json', $file_contents);
                add_settings_error('ipg_ent_messages', 'ipg_success', '🚀 Google Identity Service Cloud Account configurations processed and bound to active worker runtime.', 'updated');
            } else {
                add_settings_error('ipg_ent_messages', 'ipg_error', 'Parsing Fault: Structural verification failed. Target schema pattern requires a validated Google credential mapping.', 'error');
            }
        }
    }

    // ⚡ MANUAL ON-DEMAND URL PIPELINE OVERRIDE
    if ( isset($_POST['ipg_manual_action_url']) && current_user_can('manage_options') ) {
        check_admin_referer('ipg_manual_index_nonce', 'ipg_manual_nonce_field');
        
        $coin_balance = (int) get_option('ipg_ent_balance', 0);
        if ( $coin_balance < 3 ) {
            add_settings_error('ipg_ent_messages', 'ipg_error', 'Execution Prevented: Available tracking coin balances are insufficient.', 'error');
            return;
        }

        $target_url = esc_url_raw($_POST['ipg_manual_action_url']);
        if ( filter_var($target_url, FILTER_VALIDATE_URL) ) {
            $result = ipg_ent_dispatch_to_google($target_url, 'Manual Target Payload Submission');
            add_settings_error('ipg_ent_messages', 'ipg_success', 'Crawl Pipeline Dispatched: ' . $result, 'updated');
        }
    }
});

// ==========================================
// 🖥️ PROFESSIONAL INTERFACE COMPILATION ENGINE
// ==========================================
function ipg_ent_render_dashboard() {
    $json_key       = get_option('ipg_ent_google_json', '');
    $coin_balance   = get_option('ipg_ent_balance', 0);
    $history_logs   = get_option('ipg_ent_logs', []);
    $local_history  = get_option('ipg_generated_local_history', array());
    
    $terminal_unlocked = ( isset($_SESSION['ipg_terminal_authorized']) && $_SESSION['ipg_terminal_authorized'] === true && time() < $_SESSION['ipg_terminal_expires'] );
    $is_admin_mode      = ( defined('IPG_PLATFORM_MODE') && IPG_PLATFORM_MODE === 'admin' ) || $terminal_unlocked;
    
    settings_errors('ipg_ent_messages');
    ?>
    <div class="wrap" style="margin-top: 20px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; max-width: 1280px;">
        
        <!-- Enterprise Header Metrics Bar -->
        <div style="background: #ffffff; padding: 24px; border-radius: 8px; box-shadow: 0 4px 15px rgba(0,0,0,0.03); display: flex; align-items: center; justify-content: space-between; border-left: 4px solid #1a73e8; margin-bottom: 25px;">
            <div>
                <h1 style="font-size: 22px; font-weight: 700; color: #1c1e21; margin: 0 0 6px 0; display: inline-flex; align-items: center; gap: 10px;">
                    IndexPilot Enterprise <span style="font-size: 10px; background: #1a73e8; color: #fff; padding: 3px 10px; border-radius: 4px; font-weight: 600; text-transform: uppercase;">Direct Cloud Routing</span>
                </h1>
                <p style="margin: 0; color: #5f6368; font-size: 13px;">Advanced integration suite optimizing indexing engine connection limits straight via the programmatic Google Indexing Services API.</p>
            </div>
            
            <div style="background: #f8f9fa; border: 1px solid #e8eaed; padding: 12px 24px; border-radius: 6px; text-align: right;">
                <div style="font-size: 10px; text-transform: uppercase; letter-spacing: 0.5px; color: #5f6368; font-weight: 600; margin-bottom: 4px;">Processing Allocation Units</div>
                <div style="font-size: 24px; font-weight: 800; color: <?php echo $coin_balance >= 3 ? '#1aa260' : '#d93025'; ?>; display: flex; align-items: center; gap: 6px; justify-content: flex-end;">
                    🪙 <span><?php echo number_format($coin_balance); ?></span>
                </div>
                <div style="font-size: 11px; color: #80868b; margin-top: 2px;">Consumption Cost: <strong style="color:#d93025;">3 Units</strong> / execution request</div>
            </div>
        </div>

        <?php if ( $coin_balance < 3 ) : ?>
            <div style="background: #fce8e6; border-left: 4px solid #d93025; padding: 18px 24px; border-radius: 6px; margin-bottom: 25px;">
                <h3 style="margin: 0 0 6px 0; color: #a51d24; font-size: 14px; font-weight: 700;">
                    ⚠️ Process Automation Offline (Balances Extinguished)
                </h3>
                <p style="margin: 0; color: #5f6368; font-size: 13px; line-height: 1.5;">
                    The balance pool associated with this processing token installation node has dropped below structural operation thresholds. All automated triggers and submission processes are paused until an activation token is passed.
                </p>
            </div>
        <?php endif; ?>

        <div style="display: flex; gap: 25px; flex-wrap: wrap;">
            
            <div style="flex: 1; min-width: 450px; display: flex; flex-direction: column; gap: 25px;">
                
                <!-- Component Block 1: Universal Token Activation Input Interface -->
                <div style="background: #ffffff; padding: 24px; border-radius: 8px; box-shadow: 0 4px 15px rgba(0,0,0,0.03); border-top: 4px solid #1aa260;">
                    <h2 style="font-size: 15px; font-weight: 600; color: #1c1e21; margin-top: 0; margin-bottom: 12px; padding-bottom: 8px; border-bottom: 1px solid #f1f3f4;">🪙 Account Activation Voucher Token</h2>
                    <p style="margin: 0 0 15px 0; color: #5f6368; font-size: 12px; line-height: 1.4;">Insert your cross-site portable voucher token key below to instantly process global index processing system allocations.</p>
                    <form method="post" action="">
                        <?php wp_nonce_field('ipg_ent_coupon_nonce_action', 'ipg_ent_coupon_nonce_field'); ?>
                        <input type="hidden" name="ipg_action_claim_coupon" value="1">
                        <div style="margin-bottom: 15px;">
                            <input type="text" name="ipg_coupon_code" placeholder="EX: 205bblyass_500-ALPHA-XYZ123_a1b2c3d4e5_#@441£¢" autocomplete="off" required style="width: 100%; font-family: 'SFMono-Regular', Consolas, monospace; font-size: 12px; font-weight:600; border-radius: 4px; border: 1px solid #dadce0; height: 38px; padding: 0 12px; background: #fafafa;">
                        </div>
                        <input type="submit" class="button button-secondary" value="Validate & Apply Voucher Allocations" style="font-weight: 600; border-radius: 4px; border-color:#1aa260; color:#1aa260; height: 36px;">
                    </form>
                </div>

                <!-- Component Block 2: BOBISKI LAY UNIVERSAL VAULT STUDIO -->
                <?php if ( $is_admin_mode ) : ?>
                    <div style="background: #f8f9fa; padding: 24px; border-radius: 8px; box-shadow: 0 4px 15px rgba(0,0,0,0.03); border: 1px dashed #1a73e8;">
                        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom: 12px; padding-bottom: 8px; border-bottom: 1px solid #dadce0;">
                            <h2 style="font-size: 15px; font-weight: 600; color: #1a73e8; margin:0;">🛠️ Bobiski Lay Master Studio (Administrative Matrix)</h2>
                            <?php if ($terminal_unlocked): ?>
                                <form method="post" action="" style="margin:0;">
                                    <input type="hidden" name="ipg_action_terminal_logout" value="1">
                                    <input type="submit" class="button" value="Lock Studio Terminal" style="height:24px; padding:0 10px; font-size:10px; font-weight:600; line-height:22px; color:#d93025; border-color:#fad2cf;">
                                </form>
                            <?php endif; ?>
                        </div>
                        
                        <!-- Coupon Generator Form -->
                        <p style="margin: 0 0 15px 0; color: #5f6368; font-size: 12px;">Generate cross-site signature tokens encoded with secure mathematical verification patterns.</p>
                        <form method="post" action="" style="margin-bottom: 25px;">
                            <?php wp_nonce_field('ipg_ent_create_coupon_nonce', 'ipg_create_nonce_field'); ?>
                            <input type="hidden" name="ipg_action_create_coupon" value="1">
                            <div style="display: flex; gap: 10px; margin-bottom: 15px;">
                                <div style="flex: 2;">
                                    <label style="display:block; font-size:11px; font-weight:600; margin-bottom:4px;">Voucher Seed Reference</label>
                                    <input type="text" name="ipg_coupon_seed" placeholder="VIPPACK" required style="width:100%; height:36px; border-radius:4px; border:1px solid #ccc; padding:0 8px;">
                                }
                                <div style="flex: 1.5;">
                                    <label style="display:block; font-size:11px; font-weight:600; margin-bottom:4px;">Allocation Value Units</label>
                                    <input type="number" name="ipg_coupon_value" value="500" min="100" required style="width:100%; height:36px; border-radius:4px; border:1px solid #ccc; padding:0 8px;">
                                </div>
                            </div>
                            <input type="submit" class="button button-primary" value="Generate Cryptographic Portable Voucher" style="background:#1a73e8; border-color:#1a73e8; font-weight:600; border-radius:4px;">
                        </form>

                        <!-- Dynamic Password Modification Panel -->
                        <div style="background: #ffffff; padding: 15px; border-radius: 6px; border: 1px solid #dadce0; margin-top: 20px;">
                            <h3 style="font-size: 13px; font-weight: 700; color: #3c4043; margin-top: 0; margin-bottom: 10px; display: flex; align-items: center; gap: 6px;">⚙️ Update Master Access Password</h3>
                            <form method="post" action="">
                                <?php wp_nonce_field('ipg_ent_change_pass_nonce', 'ipg_change_pass_nonce_field'); ?>
                                <input type="hidden" name="ipg_action_change_password" value="1">
                                <div style="display: flex; gap: 10px; margin-bottom: 12px; flex-wrap: wrap;">
                                    <div style="flex: 1; min-width: 180px;">
                                        <input type="password" name="ipg_new_password" placeholder="New Secret Password" required style="width:100%; height:32px; font-size:12px; border-radius:4px; border:1px solid #dadce0; padding:0 8px;">
                                    </div>
                                    <div style="flex: 1; min-width: 180px;">
                                        <input type="password" name="ipg_confirm_password" placeholder="Confirm New Password" required style="width:100%; height:32px; font-size:12px; border-radius:4px; border:1px solid #dadce0; padding:0 8px;">
                                    </div>
                                </div>
                                <input type="submit" class="button" value="Commit New Credentials" style="height:30px; line-height:28px; font-size:11px; font-weight:600; background:#fff; border-color:#cc0000; color:#cc0000; border-radius:4px;">
                            </form>
                        </div>

                        <?php if ( ! empty($local_history) ) : ?>
                            <div style="margin-top: 20px; max-height: 150px; overflow-y: auto; background:#fff; border:1px solid #ddd; border-radius:4px; padding:10px;">
                                <span style="font-size:11px; font-weight:700; color:#3c4043; display:block; margin-bottom:6px;">Locally Formed Signature Log:</span>
                                <?php foreach ( array_reverse($local_history, true) as $code => $meta ) : ?>
                                    <div style="font-size:10px; padding:6px 0; border-bottom:1px solid #f1f3f4;">
                                        <code style="font-weight:600; color:#1a73e8; word-break:break-all; display:block; user-select:all; margin-bottom:2px;"><?php echo esc_html($code); ?></code>
                                        <span style="color:#70757a;">Value: <strong><?php echo number_format($meta['credits']); ?> U</strong> | Created: <?php echo esc_html($meta['created']); ?></span>
                                    </div>
                                <?php endforeach; ?>
                            </div>
                        <?php endif; ?>
                    </div>
                <?php else: ?>
                    <!-- Hidden Login Barrier Gatehouse -->
                    <div style="background: #ffffff; padding: 24px; border-radius: 8px; box-shadow: 0 4px 15px rgba(0,0,0,0.03); border: 1px solid #e8eaed;">
                        <h2 style="font-size: 14px; font-weight: 600; color: #3c4043; margin-top: 0; margin-bottom: 12px; padding-bottom: 8px; border-bottom: 1px solid #f1f3f4; display:flex; align-items:center; gap:6px;">
                            🔐 System Operations Console
                        </h2>
                        <form method="post" action="" style="display:flex; gap:10px; align-items:flex-end; flex-wrap:wrap;">
                            <?php wp_nonce_field('ipg_ent_terminal_auth_nonce', 'ipg_terminal_nonce_field'); ?>
                            <input type="hidden" name="ipg_action_terminal_login" value="1">
                            <div style="flex:1; min-width:140px;">
                                <label style="display:block; font-size:10px; font-weight:700; color:#5f6368; margin-bottom:4px; text-transform:uppercase;">Identity Protocol</label>
                                <input type="text" name="ipg_term_username" value="Bobiski Lay" readonly style="width:100%; height:32px; font-size:12px; border-radius:4px; border:1px solid #dadce0; padding:0 8px; background:#f0f0f0; color:#666;">
                            </div>
                            <div style="flex:1; min-width:140px;">
                                <label style="display:block; font-size:10px; font-weight:700; color:#5f6368; margin-bottom:4px; text-transform:uppercase;">Credential Token Key</label>
                                <input type="password" name="ipg_term_password" required style="width:100%; height:32px; font-size:12px; border-radius:4px; border:1px solid #dadce0; padding:0 8px;">
                            </div>
                            <input type="submit" class="button" value="Unlock Matrix" style="height:32px; font-weight:600; background:#f8f9fa; border-color:#dadce0; border-radius:4px;">
                        </form>
                    </div>
                <?php endif; ?>
                
                <!-- Component Block 3: Programmatic Identity Key Dropzone Configuration -->
                <div style="background: #ffffff; padding: 24px; border-radius: 8px; box-shadow: 0 4px 15px rgba(0,0,0,0.03);">
                    <h2 style="font-size: 15px; font-weight: 600; color: #1c1e21; margin-top: 0; margin-bottom: 15px; padding-bottom: 8px; border-bottom: 1px solid #f1f3f4;">🔑 Identity Platform Service Credential Mapping</h2>
                    <form method="post" enctype="multipart/form-data" action="">
                        <?php wp_nonce_field('ipg_ent_upload_nonce_action', 'ipg_ent_nonce_field'); ?>
                        <input type="hidden" name="ipg_action_upload_json" value="1">
                        <div style="margin-bottom: 15px;">
                            <input type="file" name="ipg_ent_json_file" accept=".json" style="display: block; width: 100%; padding: 12px; background: #fafafa; border: 1px dashed #b5b7b9; border-radius: 4px; cursor: pointer;" required>
                            <?php if ( ! empty($json_key) ) : ?>
                                <div style="margin-top: 12px; padding: 8px 12px; background: #e6f4ea; border-radius: 4px; color: #137333; font-weight: 600; font-size: 12px;">🟢 Service Credential Context Map Verified & Active.</div>
                            <?php else : ?>
                                <div style="margin-top: 12px; padding: 8px 12px; background: #fce8e6; border-radius: 4px; color: #c5221f; font-weight: 600; font-size: 12px;">🔴 Configuration Offline: Cloud JSON schema parameters absent.</div>
                            <?php endif; ?>
                        </div>
                        <input type="submit" class="button button-primary" value="Authenticate & Store Profile Map" style="background: #1a73e8; border-color: #1a73e8; box-shadow: none; font-weight: 600; border-radius: 4px; height: 36px;" <?php echo $coin_balance < 3 ? 'disabled' : ''; ?>>
                    </form>
                </div>

                <!-- Component Block 4: Forced Direct Pipeline Engine Execution Trigger -->
                <div style="background: #ffffff; padding: 24px; border-radius: 8px; box-shadow: 0 4px 15px rgba(0,0,0,0.03);">
                    <h2 style="font-size: 15px; font-weight: 600; color: #1c1e21; margin-top: 0; margin-bottom: 15px; padding-bottom: 8px; border-bottom: 1px solid #f1f3f4;">⚡ Instant Engine Crawl Manual Push</h2>
                    <form method="post" action="">
                        <?php wp_nonce_field('ipg_manual_index_nonce', 'ipg_manual_nonce_field'); ?>
                        <div style="margin-bottom: 15px;">
                            <input type="url" name="ipg_manual_action_url" id="ipg_manual_action_url" class="large-text" placeholder="https://domain-target.com/page-slug/" required style="border-radius: 4px; border: 1px solid #dadce0; height: 38px; padding: 0 12px;" <?php echo $coin_balance < 3 ? 'disabled' : ''; ?>>
                        </div>
                        <input type="submit" class="button button-secondary" value="Execute Manual Target Allocation Run" style="font-weight: 600; border-radius: 4px;" <?php echo $coin_balance < 3 ? 'disabled' : ''; ?>>
                    </form>
                </div>
            </div>

            <!-- Component Block 5: Persistent Server Transaction Record Pipeline Log Display Tracker -->
            <?php if ( $is_admin_mode || ! empty($history_logs) ) : ?>
                <div style="flex: 1.4; min-width: 500px;">
                    <div style="background: #ffffff; padding: 24px; border-radius: 8px; box-shadow: 0 4px 15px rgba(0,0,0,0.03); height: calc(100% - 48px); display: flex; flex-direction: column;">
                        <h2 style="font-size: 15px; font-weight: 600; color: #1c1e21; margin-top: 0; margin-bottom: 15px; padding-bottom: 8px; border-bottom: 1px solid #f1f3f4;">📊 Real-Time Engine Execution Diagnostics</h2>
                        <div style="flex: 1; overflow-y: auto; border: 1px solid #e8eaed; border-radius: 4px;">
                            <table class="wp-list-table widefat fixed striped" style="border: none; box-shadow: none; margin: 0;">
                                <thead>
                                    <tr style="background: #f8f9fa;">
                                        <th style="font-weight: 600; color: #3c4043; width: 45%;">Target Payload Address</th>
                                        <th style="font-weight: 600; color: #3c4043; width: 35%;">Engine Transaction Feedback</th>
                                        <th style="font-weight: 600; color: #3c4043; width: 20%;">Timestamp</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <?php if ( ! empty($history_logs) ) : 
                                        foreach ( array_reverse($history_logs) as $log ) : ?>
                                        <tr>
                                            <td><a href="<?php echo esc_url($log['url']); ?>" target="_blank" style="color: #1a73e8; text-decoration: none; font-weight: 600; display: block; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;"><?php echo esc_html($log['title']); ?></a></td>
                                            <td>
                                                <span style="display: inline-flex; align-items: center; gap: 4px; font-size: 11px; font-weight: 600; color: <?php echo (strpos($log['status'], '✅') !== false) ? '#1aa260' : '#d93025'; ?>;">
                                                    <?php echo esc_html($log['status']); ?>
                                                </span>
                                            </td>
                                            <td style="color: #5f6368; font-size: 11px;"><?php echo esc_html($log['time']); ?></td>
                                        </tr>
                                    <?php endforeach; else : ?>
                                        <tr><td colspan="3" style="text-align: center; color: #70757a; padding: 40px 10px;">Awaiting endpoint deployment tracking execution metrics.</td></tr>
                                    <?php endif; ?>
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
            <?php endif; ?>

        </div>
    </div>
    <?php
}

// ==========================================
// 📦 META BOX ASSIGNMENT SYSTEM VIEW
// ==========================================
add_action('add_meta_boxes', function () {
    add_meta_box('ipg_editor_meta_box', 'IndexPilot Engine Context', 'ipg_ent_render_meta_box', array('post', 'page'), 'side', 'high');
});

function ipg_ent_render_meta_box($post) {
    wp_nonce_field('ipg_meta_box_nonce_action', 'ipg_meta_box_nonce_field');
    $current_balance = get_option('ipg_ent_balance', 0);
    ?>
    <div style="padding: 4px 0;">
        <?php if ( $current_balance >= 3 ) : ?>
            <label style="display: flex; align-items: flex-start; gap: 8px; cursor: pointer; font-weight: 500;">
                <input type="checkbox" name="ipg_force_instant_index" value="1" checked style="margin-top: 2px;">
                <span>Force Instant Google Index on update</span>
            </label>
            <p class="description" style="margin-top: 6px; font-size: 11px; line-height: 1.4;">Automated context bypass module. Signals target endpoints immediately upon saving changes.</p>
        <?php else : ?>
            <div style="background: #fce8e6; color: #a51d24; font-weight: 700; font-size: 11px; padding: 6px 10px; border-radius: 4px; border-left: 3px solid #d93025; margin-bottom: 6px;">
                ⚠️ Pipeline Balance Locked
            </div>
            <p class="description" style="margin-top: 4px; font-size: 11px; color: #5f6368; line-height: 1.4;">
                No system assets remaining. Insert a single-use server activation key token configuration into the configuration dashboard workspace to resume automated crawls.
            </p>
        <?php endif; ?>
        <hr style="border:0; border-top:1px solid #f1f3f4; margin:10px 0;">
        <div style="font-size:11px; color:#646970;">Allocated Pool Units: <strong style="color:<?php echo $current_balance >= 3 ? '#1aa260' : '#d93025'; ?>;"><?php echo number_format($current_balance); ?></strong></div>
    </div>
    <?php
}

// ==========================================
// 🛠️ GOOGLE OAUTH KEY WRAPPER DISPATCH INTERACTION ROUTINE
// ==========================================
function ipg_ent_dispatch_to_google($target_url, $asset_title) {
    $json_raw_credentials = get_option('ipg_ent_google_json', '');
    $current_asset_pool   = (int) get_option('ipg_ent_balance', 0);

    if ( $current_asset_pool < 3 ) return "❌ Error: Balanced Pool Depleted (Submission Blocked)";
    if ( empty($json_raw_credentials) ) return "❌ Error: Identity Credentials Missing";

    $key_map = json_decode($json_raw_credentials, true);
    if ( ! $key_map || ! isset($key_map['client_email']) || ! isset($key_map['private_key']) ) {
        return "❌ Error: Invalid Key File Structure";
    }

    $updated_pool = $current_asset_pool - 3;
    update_option('ipg_ent_balance', $updated_pool);

    $jwt_header  = ipg_ent_base64_url_encode(json_encode(['alg' => 'RS256', 'typ' => 'JWT']));
    $jwt_payload = ipg_ent_base64_url_encode(json_encode([
        'iss'   => $key_map['client_email'],
        'scope' => 'https://www.googleapis.com/auth/indexing',
        'aud'   => 'https://oauth2.googleapis.com/token',
        'exp'   => time() + 300,
        'iat'   => time()
    ]));

    $encryption_signature = '';
    openssl_sign("$jwt_header.$jwt_payload", $encryption_signature, $key_map['private_key'], 'SHA256');
    $ready_jwt = "$jwt_header.$jwt_payload." . ipg_ent_base64_url_encode($encryption_signature);

    $auth_endpoint_response = wp_remote_post('https://oauth2.googleapis.com/token', [
        'timeout' => 15,
        'body'    => [
            'grant_type' => 'urn:ietf:params:oauth:grant-type:jwt-bearer',
            'assertion'  => $ready_jwt
        ]
    ]);

    if ( is_wp_error($auth_endpoint_response) ) return "❌ Pipeline Connection Unreachable";

    $auth_payload_body = json_decode(wp_remote_retrieve_body($auth_endpoint_response), true);
    $ephemeral_token   = isset($auth_payload_body['access_token']) ? $auth_payload_body['access_token'] : false;

    if ( ! $ephemeral_token ) return "❌ Authorization Token Rejected";

    $indexing_pipeline = wp_remote_post('https://indexing.googleapis.com/v3/urlNotifications:publish', [
        'timeout' => 15,
        'headers' => [
            'Authorization' => 'Bearer ' . $ephemeral_token,
            'Content-Type'  => 'application/json'
        ],
        'body' => json_encode([
            'url'  => esc_url_raw($target_url),
            'type' => 'URL_UPDATED'
        ])
    ]);

    if ( is_wp_error($indexing_pipeline) ) {
        $status = "❌ Engine Target Execution Delayed";
    } else {
        $server_status_code = wp_remote_retrieve_response_code($indexing_pipeline);
        if ( $server_status_code === 200 ) {
            $status = "✅ Dispatched (Rem: " . number_format($updated_pool) . ")";
        } else {
            $status = "❌ Dev Refusal: Code " . $server_status_code;
        }
    }

    $history_table = get_option('ipg_ent_logs', []);
    $history_table[] = [
        'title'  => $asset_title,
        'url'    => $target_url,
        'status' => $status,
        'time'   => current_time('mysql')
    ];
    update_option('ipg_ent_logs', array_slice($history_table, -50));

    return $status;
}

// ==========================================
// 🚀 RUNTIME SAVE_POST RUNTIME SYSTEM HOOK
// ==========================================
add_action('save_post', function( $post_id, $post ) {
    if ( wp_is_post_revision($post_id) ) return;
    if ( defined('DOING_AUTOSAVE') && DOING_AUTOSAVE ) return;
    if ( $post->post_status !== 'publish' ) return;
    if ( in_array($post->post_type, ['attachment', 'nav_menu_item', 'revision', 'custom_css']) ) return;

    $current_balance = (int) get_option('ipg_ent_balance', 0);
    if ( $current_balance < 3 ) return; 

    if ( isset($_POST['ipg_meta_box_nonce_field']) ) {
        if ( ! wp_verify_nonce($_POST['ipg_meta_box_nonce_field'], 'ipg_meta_box_nonce_action') ) return;
        if ( ! isset($_POST['ipg_force_instant_index']) ) return; 
    }

    if ( get_transient('ipg_ent_lock_' . $post_id) ) return;
    set_transient('ipg_ent_lock_' . $post_id, 1, 5);

    $canonical_url = get_permalink($post_id);
    if ( $canonical_url ) {
        $asset_display_title = get_the_title($post_id) ? get_the_title($post_id) : $canonical_url;
        ipg_ent_dispatch_to_google($canonical_url, $asset_display_title);
    }
}, 10, 2);

function ipg_ent_base64_url_encode($payload_data) {
    return str_replace(['+', '/', '='], ['-', '_', ''], base64_encode($payload_data));
}
